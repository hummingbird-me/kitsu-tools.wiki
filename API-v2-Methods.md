**Warning:** API v2 is under development and subject to change. Use at your own risk!

All requests are to be made to the following base URL, followed by an endpoint and appropriate parameters:

    https://hummingbird.me/api/v2

**Note**: As of [dfd15a2](https://github.com/hummingbird-me/hummingbird/commit/dfd15a2474fe639c78c800ec3cb02822a762a57e), the URL begins with *https* and not *http*.

In order to use API v2, you need to [register your application](https://hummingbird.me/apps/mine) first. Once you get your key, include it in your request headers, like so:

    X-Client-Id: 2279f89b8f7c71cdb17d

### Overview

#### Anime

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/anime/{id}` | [Get metadata by ID](#anime--get-metadata-by-id)

## Anime – Get metadata by ID or MAL-ID

    GET /anime/{id}
    GET /anime/myanimelist:{malid}

#### Parameters

- **`id`** *(optional)*  
Can be an anime ID or slug.

- **`malid`** *(optional)*  
A MyAnimeList-ID.

#### Response

Returns `200 OK` if succeeds, `404 Not Found` otherwise.

Returns an [anime object](API-v2-Structures#anime-object).