## SCHEMA

|name|type|description|
|---|---|---|
|id|UUID|ID|
|tags|string[]|tag strings|
|originalUrl|string|original image url|
|proxiedUrl|string|proxied image url|

## METHODS

- [Get Image](#get-image)
- [Search Image](#search-image)
- [Add Image](#add-image)
- [Delete Image](#delete-image)
- [Add Tags](#add-tags)

### Get Image

```
/image/:id
```

#### parameter

|name|type|description|
|---|---|---|
|id|UUID|image id.|


#### response

```
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "tags":["LGTM", "animal"],
  "originalUrl":"http://foo/bar.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/v1/image/550e8400-e29b-41d4-a716-446655440000"
}
```

### Search Image

```
GET /image/search
```

#### parameter

|name|type|description|
|---|---|---|
|q|string|query string.|

#### response

array of Image.

```
[{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "tags":["LGTM", "animal"],
  "originalUrl":"http://foo/bar.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/v1/image/550e8400-e29b-41d4-a716-446655440000"
}, {
  "id": "550e8400-e29b-41d4-a716-446655440001",
  "tags":["LGTM", "animal"],
  "originalUrl":"http://foo/bar2.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/v1/image/550e8400-e29b-41d4-a716-446655440001"
}]
```

### Add Image

```
POST /image
```

#### parameter

|name|type|description|
|---|---|---|
|url|string|original image url|
|tags|string[]|tags|

#### response

appended Image.

```
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "tags":["LGTM", "animal"],
  "originalUrl":"http://foo/bar.jpg",
  "proxiedUrl":"http://atami.kikurage.xyz/v1/image/550e8400-e29b-41d4-a716-446655440000"
}
```

### Delete Image

```
DELETE /image/:id
```

#### parameter

nothing.

#### response

status code only.

### Add Tags

```
POST /image/:id/tag
```

#### parameter

|name|type|description|
|---|---|---|
|tags|string[]|appended tags|

#### response

status code only.