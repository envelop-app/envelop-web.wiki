## Index file

* **Path:** `/index`
* **Encrypted:** yes

```
{
  "files": [
    {
      "id": "DOC_SHORT_HASH",
      "url": "DOC_LONG_HASH/file.ext",
      "size": 1234567890,
      "content_type: "png",
      "created_at": "2008-03-01T13:00:00Z",
      "uploaded": true,
      "deleted": false,
      "num_parts": 3
    },
    ...
  ]
}
```

**Notes**
  * `content_type` is optional
  * `DOC_SHORT_HASH` is 6 characters long and contains only [A-Za-z0-9]
  * `DOC_LONG_HASH` is 24 characters long and contains only [A-Za-z0-9]

## Doc file

* **Path:** `/DOC_SHORT_HASH`
* **Encrypted:** no

```
{
  "id": "DOC_SHORT_HASH",
  "url": "DOC_LONG_HASH/file",
  "size": 1234567890,
  "content_type: "png",
  "created_at": "2008-03-01T13:00:00Z",
  "uploaded": true,
  "deleted": false,
  "num_parts": 3
}
```

**Notes**
  * Doc object json format is the same as the individual docs inside the index file

## Raw file

* **Path:** 
  - If file size smaller than the part size: `DOC_LONG_HASH/file`
  - If file size bigger than the part size, each part: `DOC_LONG_HASH/file.partN`
* **Encrypted:** no
* `Content-Type` should always be `application/octet-stream`
