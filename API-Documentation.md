# Tags




## Get all tags
* Request: `GET /api/v1.0/tags`
* Returns:
```
[
  {
    "end": 1442714821151,
    "tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe8336190b",
    "start": 1442714821151,
    "tag_name": "label1",
    "user_id": "octopicorn",
    "metadata": {}
  },
  {
    "end": 1442714821151,
    "tag_id": "c1f6e1f2-c964-48c0-8cdd-fafe83361977",
    "start": 1442714821151,
    "tag_name": "label2",
    "user_id": "octopicorn",
    "metadata": {}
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
    "tag_name": "label1",
    "user_id": "octopicorn",
    "metadata": {}
  }
```
