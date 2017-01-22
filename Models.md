### Teacher

Enums are signaled with their options eg "a|b|c|d", others are the primitive type shown.

```json
{
  "id": 1,
  "name": "Juan",
  "email": "monotributer@mail.com",
  "gender": "male|female",
  "birthday": "2012-04-23T18:25:43.511Z",
  "picture": {
    "large": null,
    "medium": null,
    "thumb": null
  },
  "location": {
    "latitude": -34.56,
    "longitude": 45.89
  },
  "class_cost": 0,
  "subjects": [
    {
      "id": 2,
      "name": "math",
      "levels": [
        "general|elementary|high|college",
        "general|elementary|high|college",
        "general|elementary|high|college"
      ]
    }
  ],
  "expertise": {
    "value": "A+|A|B|C|D|E|F"
  },
  "rating": {
    "letter": "yellow|orange|green|blue|purple|black"
  }
}
```

### Student

```json
{
  "id": 2,
  "name": "carlos",
  "email": "test@gmail.com",
  "gender": "male",
  "birthday": "2012-04-23T18:25:43.511Z",
  "location": {
    "latitude": 31.22,
    "longitude": 56.77
  }
}
```
