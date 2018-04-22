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

- `refreshToken` to obtain a brand new *token* with renewed expiration time for **non-expired tokens**.

```graphql
mutation RefreshToken($token: String!) {
  refreshToken(input: {token: $token}) {
    token
    payload
  }
}
```
