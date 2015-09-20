# Tags


## Create new tag
* Method: `POST`
* URL: `/api/v1.0/tags`
* Params: `None`
* Body: 
```
  {
    "end": 1442714821151,
    "start": 1442714821151,
    "tag_name": "label_1",
    "user_id": "octopicorn",
    "metadata": {
       "example": "the metadata field can contain any key / value pairs that you need"
     }
  }
```
* Response body:
```
{"tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe8336190b"}
```

## Get all tags
* Method: `GET`
* URL: `/api/v1.0/tags`
* Params: `None`
* Body: `None`
* Response body:
```
[
  {
    "end": 1442714821151,
    "tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe8336190b",
    "start": 1442714821151,
    "tag_name": "label_1",
    "user_id": "octopicorn",
    "metadata": {
       "example": "the metadata field can contain any key / value pairs that you need"
     }
  },
  {
    "end": 1442714821151,
    "tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe83361977",
    "start": 1442714821151,
    "tag_name": "label_2",
    "user_id": "octopicorn",
    "metadata": {
       "example": "the metadata field can contain any key / value pairs that you need"
     }
  }
]
```


## Get a specific tag
* Request: `GET /api/v1.0/tags/<tag_id>`
* Returns:
```
  {
    "end": 1442714821151,
    "tag_id": <tag_id>,
    "start": 1442714821151,
    "tag_name": "label_1",
    "user_id": "octopicorn",
    "metadata": {
       "example": "the metadata field can contain any key / value pairs that you need"
     }
  }
```

# Notes
* [Designing a REST API with Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)