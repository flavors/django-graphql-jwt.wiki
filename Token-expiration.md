This package supports two refresh methods.

* [Single token refresh](#single-token-refresh) (by default)
* [Long running refresh tokens](#long-running-refresh-tokens) `django-graphql-jwt >= 0.1.14`


# Single token refresh

Obtain a brand new token with renewed expiration time for non-expired tokens.

## Custom settings

```py
GRAPHQL_JWT = {
    'JWT_VERIFY_EXPIRATION': True,
    'JWT_EXPIRATION_DELTA': timedelta(minutes=5),
    'JWT_REFRESH_EXPIRATION_DELTA': timedelta(days=7),
}
```

It means that you need to refresh every 5 mins and even you keep on refreshing token every 5 mins, you will still be logout in 7 days after the first token has been issued.

## Queries

```graphql
mutation RefreshToken($token: String!) {
  refreshToken(token: $token) {
    token
    payload
  }
}
```

**Refresh and keeping tokens alive**

![before](https://user-images.githubusercontent.com/5514990/34951332-e67845f0-fa3b-11e7-8e72-09d610e73025.png)

**Refresh after 4 minutes...**

![after](https://user-images.githubusercontent.com/5514990/34951331-e2ff9680-fa3b-11e7-8f0a-dbb3845367a7.png)

1. Token issued

```
exp = orig_iat + JWT_EXPIRATION_DELTA
refreshToken (t): exp = t + JWT_EXPIRATION_DELTA
```

2. Signature expiration (login is required)

```
when: t = exp
exp = refresh_at + JWT_EXPIRATION_DELTA
verifyToken (t): error! if JWT_VERIFY_EXPIRATION=true
```

3. Refresh expiration

```
when: t = orig_iat + JWT_REFRESH_EXPIRATION_DELTA
refreshToken (t): error!
```


# Long running refresh tokens

Refresh tokens stored on database.

Add `graphql_jwt.refresh_token` to your *INSTALLED_APPS* settings:

```py
INSTALLED_APPS = [
    ...
    'graphql_jwt.refresh_token.apps.RefreshTokenConfig',
    ...
]
```

## Custom settings

```py
GRAPHQL_JWT = {
    'JWT_VERIFY_EXPIRATION': True,
    'JWT_LONG_RUNNING_REFRESH_TOKEN': True,
    'JWT_EXPIRATION_DELTA': timedelta(minutes=5),
    'JWT_REFRESH_EXPIRATION_DELTA': timedelta(days=7),
}
```

It means that you need to refresh every 5 mins and you need to replace your refresh token in 7 days after it has been issued.


## Schema

Add mutations to the root schema.

```py
import graphene
import graphql_jwt


class Mutations(graphene.ObjectType):
    token_auth = graphql_jwt.ObtainJSONWebToken.Field()
    verify_token = graphql_jwt.Verify.Field()
    refresh_token = graphql_jwt.Refresh.Field()
    revoke_token = graphql_jwt.Revoke.Field()

schema = graphene.Schema(mutation=Mutations)
```

## Queries

- `tokenAuth` to authenticate the user and obtain the JSON Web Token and refresh token.

```graphql
mutation TokenAuth($username: String!, $password: String!) {
  tokenAuth(username: $username, password: $password) {
    token
    refreshToken
  }
}
```

- `refreshToken` to refresh the *token* using a valid `refreshToken`.

```graphql
mutation RefreshToken($refreshToken: String!) {
  refreshToken(refreshToken: $refreshToken) {
    token
    refreshToken
    payload
  }
}
```

- `revokeToken` to revoke a valid `refreshToken`.

```graphql
mutation RevokeToken($refreshToken: String!) {
  revokeToken(refreshToken: $refreshToken) {
    revoked
  }
}
```

## Unlimited refresh

Configure the `JWT_REFRESH_EXPIRED_HANDLER` setting that checks if the refresh token is expired.

```py
GRAPHQL_JWT = {
    'JWT_VERIFY_EXPIRATION': True,
    'JWT_LONG_RUNNING_REFRESH_TOKEN': True,
    'JWT_REFRESH_EXPIRED_HANDLER': lambda orig_iat, context: False,
}
```

## One time only use refresh token
Automatically revoke a refresh token after it has been used.

```py
from django.dispatch import receiver

from graphql_jwt.refresh_token.signals import refresh_token_rotated


@receiver(refresh_token_rotated)
def refresh_token_rotated(sender, refresh_token, **kwargs):
    refresh_token.revoke()
```

## Clear refresh tokens

Delete revoked refresh tokens with `cleartokens` command.

```sh
$ python manage.py cleartokens --help

usage: cleartokens [--expired]

optional arguments:
  --expired             Clears expired tokens
```

The `--expired` argument allows the user to remove those refresh tokens whose lifetime is greater than the amount specified by `JWT_REFRESH_EXPIRATION_DELTA` settings.