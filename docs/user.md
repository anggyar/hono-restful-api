# User Api Spec

<!-- !REGISTER -->

## Register User

Endpont: POST /api/users

Request Body :

```json
{
  "username": "anggyar",
  "password": "rahasia",
  "name": "Anggyar Muhamad Yahya"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "anggyar",
    "name": "Anggyar Muhamad Yahya"
  }
}
```

Response Body (Failed) :

```json
{
  "errors": "username must not blank"
}
```

<!-- !LOGIN -->

## Login User

Endpont: POST /api/users/login

Request Body :

```json
{
  "username": "anggyar",
  "password": "rahasia"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "anggyar",
    "name": "Anggyar Muhamad Yahya",
    "token": "token"
  }
}
```

Response Body (Failed) :

```json
{
  "errors": "Username or password is wrong"
}
```

<!-- !GET -->

## Get User

Endpont: GET /api/users/current
Request Header:

- X-API-TOKEN: token

Response Body (Success):

```json
{
  "data": {
    "username": "anggyar",
    "name": "Anggyar Muhamad Yahya"
  }
}
```

Response Body (Failed) :

```json
{
  "errors": "Unauthorized"
}
```

<!-- !UPDATE -->

## Update User

Endpont: PATCH /api/users/current

Request Header:

- X-API-TOKEN: TOKEN

Request Body:

```json
{
  "name": "Anggyar baru",
  "password": "rahasia baru"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "anggyar",
    "name": "Anggyar Lagi"
  }
}
```

Response Body (Failed) :

```json
{
  "errors": "Unauthorized"
}
```

<!-- !LOGOUT -->

## Logout User

Endpont: DELETE /api/users/current

Request Header:

- X-API-TOKEN: TOKEN

Request Body:

```json
{
  "data": "OK"
}
```

Response Body (Success):

```json
{
  "data": {
    "username": "anggyar",
    "name": "Anggyar Muhamad Yahya"
  }
}
```

Response Body (Failed) :

```json
{
  "errors": "Unauthorized"
}
```
