# Teachers

> POST to create account

URL: /teachers

Auth: Not required

Expected params:

```json
{
	"email": "asd@gmail.com",
	"name": "charly",
	"password": "secret",
	"gender": "male",
	"birthday": "2012-04-23T18:25:43.511Z",
  "picture": "send_in_multipart.jpg/bmp"
}
```

Response:

https://github.com/uTeach/uteach-ws/wiki/Models#teacher

> PUT to update teacher

URL: /teachers/$id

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

https://github.com/uTeach/uteach-ws/wiki/Models#teacher

> GET to see teacher's info

URL: /teachers/$id

Auth: Required

Response:

https://github.com/uTeach/uteach-ws/wiki/Models#teacher

> GET to see all teachers

URL: /teachers

Auth: Required

Permitted params:

```json
{
  "page": 1,
  "per": 1
}
```

Response (array):

https://github.com/uTeach/uteach-ws/wiki/Models#teacher
