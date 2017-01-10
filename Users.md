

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
  "id": 4,
  "name": "charly",
  "email": "asd2@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": {
    "large": null,
    "medium": null,
    "thumb": null
  },
  "expertise": {
    "value": 0,
    "color": "white",
    "picture": {
      "large": null,
      "medium": null,
      "thumb": null
     }
  }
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
  "id": 4,
  "name": "charly",
  "email": "asd2@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": {
    "large": null,
    "medium": null,
    "thumb": null
  },
  "expertise": {
    "value": 0,
    "color": "white",
    "picture": {
      "large": null,
      "medium": null,
      "thumb": null
     }
  }
}
```

> GET to see user's info

URL: /users/$id

Auth: Required

Response:

```json
{
  "id": 4,
  "name": "charly",
  "email": "asd2@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": {
    "large": null,
    "medium": null,
    "thumb": null
  },
  "expertise": {
    "value": 0,
    "color": "white",
    "picture": {
      "large": null,
      "medium": null,
      "thumb": null
     }
  }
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
	  "id": 4,
	  "name": "charly",
	  "email": "asd2@gmail.com",
	  "gender": "male",
	  "birthday": "2012-04-23T18:25:43.511Z",
	  "picture": {
	    "large": null,
	    "medium": null,
	    "thumb": null
	  },
		"expertise": {
			"value": 0,
			"color": "white",
			"picture": {
				"large": null,
				"medium": null,
				"thumb": null
			}
		}
	},
	{
	  "id": 5,
	  "name": "john",
	  "email": "asd3@gmail.com",
	  "gender": "male",
	  "birthday": "2012-04-23T18:25:43.511Z",
	  "picture": {
	    "large": null,
	    "medium": null,
	    "thumb": null
	  },
		"expertise": {
    	"value": 0,
  		"color": "white",
    	"picture": {
    		"large": null,
    		"medium": null,
    		"thumb": null
    	}
    }
  }
]

```