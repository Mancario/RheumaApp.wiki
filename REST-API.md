Note: REST calls can easily be tested with [Postman](https://www.getpostman.com/).

# Base URL

The base url for all REST calls is `<servername>/monitoring/api`.  All URLs below are relative to this base url.

# Authentication & Authorization

All REST calls except login must be authenticated with [JWT](https://jwt.io/).

## Obtaining a token (login)

`POST` the user's `credentials` to `/auth/login`, where `credentials` is a JSON document of the following form:
```
{
    "username": "<a username>",
    "password": "<a password>"
}
```

The result will be a JSON document with a field `success`.  If `success` is `true`, then the `token` field will be set to the auth token.  If `success` is `false`, the login was not successful and no token will be returned.

![](http://i.imgur.com/8pLJ5I3.png)

https://www.jsonwebtoken.io/
expire header - npm lib for parsing

=> fuer dev env auf 1 woche, weil man dann mit postman nicht wahnsinnig wird, aber im live-betrieb eher nur 5 min, d.h. sie sollten eigentlich vor jeder sync-action lieber das token refreshen.

/login/refresh endpoint machen, wo man token neu bekommt, wenn man noch eingelogt ist, und 401 wenn abgelaufen

# Authorization