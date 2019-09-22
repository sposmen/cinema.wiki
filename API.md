# V1

## Endpoint URL

URL: `https://sposmen-cinema.herokuapp.com/v1`

**Headers**:
```
Content-Type:application/json
```

## Movies

### Create a Movie

Method: `POST`

Endpoint: `/v1/movies`

Attributes:

- `name`: Name of the Movie
- `description`: Description of the movie
- `image_url`: Movie image
- `days_show`: Boolean array of week days when the movie is shown Monday to Sunday

  e.g.: If the movie is shown on Monday, Wednesday and Friday the array is `[true, false, true, false, true, false, false]`

Request example:

Body:
```json
{
  "name": "Gone with the Wind",
  "description": "A manipulative woman and a roguish man conduct a turbulent romance during the American Civil War and Reconstruction periods.",
  "image_url": "https://m.media-amazon.com/images/M/MV5BYjUyZWZkM2UtMzYxYy00ZmQ3LWFmZTQtOGE2YjBkNjA3YWZlXkEyXkFqcGdeQXVyNzkwMjQ5NzM@._V1_SY1000_CR0,0,652,1000_AL_.jpg",
  "days_shown": [true, false, true, false, true, false, false]
}
```

**On Success Response example:**

HTTP Response code: 201

Body:

```json
{
    "id": 7,
    "name": "Gone with the Wind",
    "description": "A manipulative woman and a roguish man conduct a turbulent romance during the American Civil War and Reconstruction periods.",
    "image_url": "https://m.media-amazon.com/images/M/MV5BYjUyZWZkM2UtMzYxYy00ZmQ3LWFmZTQtOGE2YjBkNjA3YWZlXkEyXkFqcGdeQXVyNzkwMjQ5NzM@._V1_SY1000_CR0,0,652,1000_AL_.jpg",
    "days_shown": [
        true,
        false,
        true,
        false,
        true,
        false,
        false
    ]
}
```

**On Error Response example:**

HTTP Response code: 4xx

Body for general error:

```json
{
    "error": "days_shown is missing"
}
```

Body for specific error:

```json
{
    "image_url": [
        "is not a valid URL"
    ]
}
```
