Welcome to the uteach-ws wiki!

# Users

> POST to create account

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


