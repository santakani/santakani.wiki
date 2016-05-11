# Format & naming

PHP model, JSON return and JavaScript model have the same attribute structure. Since PHP/Laravel uses underscore_case instead of camelCase, all models from backend to frontend use underscore_case in attribute naming.

Example:
```json
{
    "id": 17,
    "name": "Foo Bar",
    "role": "admin"
}
```

# User

# Image

## API

### index `GET /image`

### show `GET /image/{id}`

### store `POST /image`

### update `PUT/PATCH /image/{id}`

### destroy `DELETE /image/{id}`

## Attributes

Examples:

```json
{
    "id": 16210,
    "mime_type": "image/jpeg",
    "width": 1920,
    "height": 1200,
    "external_url": "",
    "user_id": 289,
    "url": "http://santakani.com/image/16210",
    "file_urls": {
        "full": "http://santakani.com/storage/image/16/210/full.jpg",
        "large": "http://santakani.com/storage/image/16/210/large.jpg",
        "medium": "http://santakani.com/storage/image/16/210/medium.jpg",
        "thumb": "http://santakani.com/storage/image/16/210/full.jpg"
    }
}
```

```json
{
    "id": 16210,
    "mime_type": "image/jpeg",
    "width": 900,
    "height": 400,
    "external_url": "",
    "user_id": 289,
    "url": "http://santakani.com/image/16210",
    "file_urls": {
        "full": "http://santakani.com/storage/image/16/210/full.jpg",
        "large": "http://santakani.com/storage/image/16/210/full.jpg",
        "medium": "http://santakani.com/storage/image/16/210/medium.jpg",
        "thumb": "http://santakani.com/storage/image/16/210/full.jpg"
    }
}
```

```json
{
    "id": 16210,
    "mime_type": "video/youtube",
    "width": 1920,
    "height": 1080,
    "external_url": "https://youtu.be/McAO6-WFkTw",
    "user_id": 289,
    "url": "http://santakani.com/image/16210",
    "file_urls": ""
}
```

### id `int`

### mime_type `string`

Allowed image formats: image/jpeg, image/png, image/gif, image/bmp, image/svg.

Allowed video formats: video/youtube, video/vimeo.

### width `int`

### height `int`

### external_url `int`

When the image model is a YouTube/Vimeo video, it has external_url attribute. This is the link of video page on YouTube or Vimeo. PHP/JavaScript can render it into an embeded video.

### user_id `int`

### url `string`

### file_urls `array`

Images should have four sizes:

* full, compressed image with original size.
* large, max 1200x1200px, only exist if original image is larger than 1200px. If not exist, return full size.
* medium, max 600x600px, only exist if original image is larger than 600px. If not exist, return full size.
* thumb, 300x300px or smaller square image.

# Country

# City

# Tag

# Designer

# Place
