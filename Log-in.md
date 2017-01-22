
# Log in

> POST to log in with facebook/google

URL: /oauth/token

Auth: Not required

Expected params:

```json
{
  "grant_type": "assertion",
  "assertion": "token" ,
  "user_type": "Teacher"
  "provider": "facebook"/"google"
}

```

Response:

```json
{
  "access_token": "f148ed1ece66589c3f637745cdae345c94a66c0be31b19abeb098edc155b298a",
  "token_type": "bearer",
  "expires_in": 86400,
  "refresh_token": "7bb93e22de7ebb410dac83572e07a71e490a4deea8acedd3bab5154f2533ea5d",
  "created_at": 1484172787,
  "user_type": "Teacher"
}
```

> POST to refresh token

URL: /oauth/token

Auth: Not required

Expected params:

```json
{
  "grant_type": "refresh_token",
  "refresh_token": "7bb93e22de7ebb410dzz83572e07a71e490a4deea8acedd3bab5154f2533ea5d" 
}

```

Response:

```json
{
  "access_token": "f148ed1ece66589c3f637745cdae345c94a66c0be31b19abeb098edc155b298a",
  "token_type": "bearer",
  "expires_in": 86400,
  "refresh_token": "7bb93e22de7ebb410dac83572e07a71e490a4deea8acedd3bab5154f2533ea5d",
  "created_at": 1484172787,
  "user_type": "Student"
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
  "created_at": 1481752700,
  "user_type": "Teacher"
}
```