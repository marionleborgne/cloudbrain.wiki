# Tags
## Create new tag
<timestamp> values must be in ms.
* Method: `POST`
* URL: `/api/v1.0/tags`
* Params: `None`
* Body: 
```
  {
    "end": <timestamp>,
    "start": <timestamp>,
    "tag_name": <string>,
    "user_id": <uuid>,
    "metadata": {
       "example": "the metadata field can contain anything"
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
    "end": <timestamp>,
    "start": <timestamp>,
    "tag_name": <string>,
    "user_id": <uuid>,
    "metadata": {
       "example": "the metadata field can contain anything"
     }
  },

     ...

  {
    "end": <timestamp>,
    "start": <timestamp>,
    "tag_name": <string>,
    "user_id": <uuid>,
    "metadata": {
       "example": "the metadata field can contain anything"
     }
  }
]
```


## Get a specific tag
* Request: `GET /api/v1.0/tags/<tag_id>`
* Returns:
```
  {
    "end": <timestamp>,
    "start": <timestamp>,
    "tag_name": <string>,
    "user_id": <uuid>,
    "metadata": {
       "example": "the metadata field can contain anything"
     }
  }
```

# Aggregates

## Get all aggregates

* Method: `GET`
* URL: `api/v1.0/tags/aggregates`
* Params: `None`
* Body: `None`
* Response body:
```
{
  tag_name: <string>,
  metric: <string>,
  start: <timestamp>,
  end: <timestamp>
}
```

# Notes
* [Designing a REST API with Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)