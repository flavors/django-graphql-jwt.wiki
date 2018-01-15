Token expiration
----------------

Refresh and keeping tokens alive.

![before](https://user-images.githubusercontent.com/5514990/34951332-e67845f0-fa3b-11e7-8e72-09d610e73025.png)

Refresh after 4 minutes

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

Signature verification is disabled by default `JWT_VERIFY_EXPIRATION=false`.
