- `tokenAuth` to authenticate the user and obtain the JSON Web Token.

```graphql
mutation TokenAuth($username: String!, $password: String!) {
  tokenAuth(input: {username: $username, password: $password}) {
    token
  }
}
```

- `verifyToken` to confirm that the *token* is valid.

```graphql
mutation VerifyToken($token: String!) {
  verifyToken(input: {token: $token}) {
    payload
  }
}
```

## Single token refresh

- `refreshToken` to obtain a brand new *token* with renewed expiration time for **non-expired tokens**.

```graphql
mutation RefreshToken($token: String!) {
  refreshToken(input: {token: $token}) {
    token
    payload
  }
}
```

## Long running refresh tokens 

- `refreshToken` to refresh the *token* using a valid `refreshToken`.

```graphql
mutation RefreshToken($refreshToken: String!) {
  refreshToken(input: {refreshToken: $refreshToken}) {
    token
    refreshToken
    payload
  }
}
```

- `revokeToken` to revoke a valid `refreshToken`.

```graphql
mutation RevokeToken($refreshToken: String!) {
  revokeToken(input: {refreshToken: $refreshToken}) {
    revoked
  }
}
```