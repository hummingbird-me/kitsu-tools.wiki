**Warning:** API v2 is under development and subject to change. Use at your own risk!

All requests are to be made to the following base URL, followed by an endpoint and appropriate parameters:

    http://hummingbird.me/api/v2

### Overview

#### Anime

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/anime/{id}` | [Get metadata by ID](#anime--get-metadata-by-id)

## Anime – Get metadata by ID

    GET /anime/{id}

#### Parameters

- **`id`** *(required)*  
Can be an anime ID or slug.

#### Response

Returns `200 OK` if succeeds, `404 Not Found` otherwise.

Returns an [anime object](API-v2-Structures#anime-object).