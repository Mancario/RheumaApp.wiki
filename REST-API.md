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


# Authorization