
# Users

> POST to create account

URL: /users

Auth: Not required

Expected params:

```json
{
	"email": "asd@gmail.com",
	"name": "charly",
	"password": "secret",
	"gender": "male",
	"birthday": "2012-04-23T18:25:43.511Z"
}

Also accepts "picture" as image file
```

Response:

```json
{
  "id": 2,
  "name": "charly",
  "email": "asd@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": "/pictures/original/missing.png"
}
```

> PUT to update user

URL: /users/$id

Auth: Required

Permitted params:

```json
{
	"email": "asd@gmail.com",
	"name": "charly",
	"password": "secret",
	"gender": "male",
	"birthday": "2012-04-23T18:25:43.511Z"
}
```

Response:

```json
{
  "id": 2,
  "name": "charly",
  "email": "asd@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": "/pictures/original/missing.png"
}
```

> GET to see user's info

URL: /users/$id

Auth: Required

Response:

```json
{
  "id": 2,
  "name": "charly",
  "email": "asd@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": "/pictures/original/missing.png"
}
```

> GET to see all users

URL: /users

Auth: Required

Permitted params:

```json
{
  "page": 1,
  "per": 1
}
```

Response:

```json
[
  {
    "id": 2,
    "name": "charly",
    "email": "asd@gmail.com",
    "gender": "male",
    "birthday": "2012-04-23T18:25:43.511Z",
    "picture": "/pictures/original/missing.png"
  },
  {
    "id": 3,
    "name": "jhon",
    "email": "jhon@gmail.com",
    "gender": "male",
    "birthday": "2012-04-23T18:25:43.511Z",
    "picture": "/pictures/original/missing.png"
  }
]

```