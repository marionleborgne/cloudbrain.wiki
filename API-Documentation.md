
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
   "id": <uuid>,
   "name": <string>
 },
   ...
 {
   "id": <uuid>,
   "name": <string>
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
  "id": <user_id>,
   "name": <string>
}

```
## Create a user
* Method: `POST`
* URL: `/api/v1.0/users`
* Params: `None`
* Body: 
```
{"name": <string>}
```
* Return body:
```
{"id": <uuid>}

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
    "metadata": {
       "example": "the metadata field can contain anything"
     }
  }
```
* Response body:
```
{"tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe8336190b"}
```

## Retrieve all tags
* Method: `GET`
* URL: `/api/v1.0/users/<user_id>/tags`
* Params: [Optional] If not specified, all tags will be returned. Otherwise you can pass `tag_name (string)` to narrow down the results.
* Body: `None`
* Response body:
```
[
  {
    "tag_id": <string>,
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
    "tag_id": <string>,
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


## Retrieve a specific tag
* Request: `GET /api/v1.0/users/<user_id>/tags/<tag_id>`
* Returns:
```
  {
    "tag_id": <string>,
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

Aggregates types:
* `avg`
* `max`
* `min`

## Get all aggregates
Get all data aggregates for a specific user and tag. Filtered by device_id, device_types, and metric.
* Method: `GET`
* URL: `api/v1.0/users/<user_id>/tags/<tag_id>/aggregates`
* Params: [Optional] If not specified, all aggregates will be returned. Otherwise you can pass the `device_type (string)` or a range of `metric (string)` to narrow down the results.
* Body: `None`
* Response body:
```
[
 {
  "aggregate_id": <uuid>,
  "user_id": <string>,
  "tag_id": <string>,
  "device_type": <string>,
  "aggregate_type": "avg",
  "aggregate_value": <float>,
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
 },
  ...
 {
  "aggregate_id": <uuid>,
  "user_id": <string>,
  "tag_id": <string>,
  "device_type": <string>,
  "aggregate_type": "avg",
  "aggregate_value": <float>,
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
 }
]
```

## Retrieve a specific data aggregate 
*Not implemented. Pushed to a later release.*
* Method: `GET`
* URL: `api/v1.0/users/<user_id>/tags/<tag_id>/aggregates/<aggregate_id>`
* Params: `None`
* Body: `None`
* Response body:
```
{
  "id": <uuid>,
  "type": "avg"
  "value": <float>,
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
}
```

## Create aggregate 
*Not implemented. Pushed to a later release.*
* Method: `POST`
* URL: `api/v1.0/users/<user_id>/tags/<tag_id>/aggregates`
* Params: `None`
* Body: 
```
{
  "type": "avg"
  "value": <float>,
  "metric": <string>,
  "start": <timestamp>,
  "end": <timestamp>
}
```
* Response body:
```
{id: "c1f6e1f2-c964-48c0-8cdd-fafe8336190b"}
```


# Notes
* [Designing a REST API with Flask](http://blog.miguelgrinberg.com/post/designing-a-restful-api-with-python-and-flask)