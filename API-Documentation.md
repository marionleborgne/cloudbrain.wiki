# Tags
Tags are a way to label sensor data between a `start` and `end` date.

## Create new tag
Timestamp values must be in ms.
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

# Tag aggregates
Aggregates types can be one of [`average`, `min`, `max`]

### Get all aggregates
* Method: `GET`
* URL: `api/v1.0/tags/<tag_id>/aggregates`
* Params: `None`
* Body: `None`
* Response body:
```
{
  "aggregate_type": "sum"
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
}
```

# Notes
* [Designing a REST API with Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)