
# Log in

> POST to log in with facebook

URL: /oauth/token

Auth: Not required

Expected params:

```json
{
  "grant_type": "assertion",
  "assertion": "token" 
}

```

Response:

** CORREGIR **

```json
{
  "id": 2,
  "name": "juancho",
  "email": "juancho@aguanteelmonotributo.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": "/pictures/original/missing.png"
}
```

> POST to natively log in

URL: /oauth/token

Auth: Not required

Permitted params:

```json
{
  "grant_type": "password",
  "password": "secret",
  "username": "asd@gmail.com"
}
```

Response:

```json
{
  "access_token": "c637193e1eb0fb152f8bf9bca106fd54d8ac3c3b1a1f498121ae7bffed7a91b5",
  "token_type": "bearer",
  "expires_in": 86400,
  "refresh_token": "f5b3af18aba89ed177866df5b2d20e01180e03ae49968e2a9bade8df4173caf5",
  "created_at": 1481752700
}
```