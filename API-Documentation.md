
# Users
## Retrieve all users
* Method: `GET`
* URL: `/api/v1.0/users`
* Params: `None`
* Body: `None`
* Return body:
```
[
 {
   "user_id": <uuid>,
   "user_name": <string>
 },
   ...
 {
   "user_id": <uuid>,
   "user_name": <string>
 }
]
```

## Retrieve a specific user
* Method: `GET`
* URL: `/api/v1.0/users/<user_id>`
* Params: `None`
* Body: `None`
* Return body:
```
{
  "user_id": <uuid>,
   "user_name": <string>
}

```
## Create a user
* Method: `POST`
* URL: `/api/v1.0/users`
* Params: `None`
* Body: 
```
{"user_name": <string>}
```
* Return body:
```
{"user_id": <uuid>}

```


# Tags
Tags are a way to label sensor data between a `start` and `end` date.

## Create new tag
Timestamp values must be in ms.
* Method: `POST`
* URL: `/api/v1.0/users/<user_id>/tags`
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
* URL: `/api/v1.0/users/<user_id>/tags`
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
* Request: `GET /api/v1.0/users/<user_id>/tags/<tag_id>`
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

### Get all aggregates
* Method: `GET`
* URL: `api/v1.0/users/<user_id>/tags/<tag_id>/aggregates`
* Params: `None`
* Body: `None`
* Response body:
```
{
  "aggregate_id": <uuid>,
  "aggregate_type": "sum"
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
}
```

# Notes
* [Designing a REST API with Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)