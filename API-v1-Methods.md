All requests are to be made to the following base URL, followed by an endpoint and appropriate parameters:

**Note**: Though this version of the API still works with *http*, it is recommended to use *https*.

    http://hummingbird.me/api/v1

### Overview

#### Anime

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/anime/{id}` | [Get metadata by ID](#anime--get-metadata-by-id)
`GET` | `/search/anime` | [Search by title](#anime--search-by-title)

#### Library

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/users/{username}/library` | [Get all entries](#library--get-all-entries)
`POST` | `/libraries/{id}` | [Add/Update entry](#library--addupdate-entry)
`POST` | `/libraries/{id}/remove` | [Remove entry](#library--remove-entry)

#### User

Method | Endpoint | Usage
:-----:|----------|------
`POST` | `/users/authenticate` | [Authenticate](#user--authenticate)
`GET` | `/users/{username}` | [Get information](#user--get-information)
`GET` | `/users/{username}/feed` | [Get activity feed](#user--get-activity-feed)
`GET` | `/users/{username}/favorite_anime` | [Get favorite anime](#user--get-favorite-anime)

## Anime – Get metadata by ID

    GET /anime/{id}

#### Parameters

- **`id`** *(required)*  
Can be an anime ID or slug.
- **`title_language_preference`** *(optional)*  
Can be one of `canonical`, `english`, `romanized`.  
If omitted, `canonical` will be used.

#### Response

Returns `200 OK` if succeeds, `500 Internal Server Error` otherwise.

Returns an [anime object](API-v1-Structures#anime-object). `title` and `alternate_title` values depend on `title_language_preference` parameter.

## Anime – Search by title

    GET /search/anime

Supports fuzzy search.

#### Parameters

- **`query`** *(required)* Search query text.

#### Response

Returns `200 OK`.

Returns an array of [anime objects](API-v1-Structures#anime-object). The array can be empty. Results are limited to 7 anime objects.

## Library – Get all entries

    GET /users/{username}/library

#### Parameters

- **`username`** *(required)*
- **`status`** *(optional)*  
Can be one of `currently-watching`, `plan-to-watch`, `completed`, `on-hold`, `dropped`.  
If omitted, results will include all statuses.

#### Response

Returns `200 OK` if succeeds, **Invalid JSON Object** otherwise.

Returns an array of [library entry objects](API-v1-Structures#library-entry-object). The array can be empty.

## Library – Add/Update entry

    POST /libraries/{id}

This method requires authentication.

#### Parameters

- **`id`** *(required)*  
Can be an anime ID or slug.
- **`auth_token`** *(required)* [User authentication](#user--authenticate) token.
- **`status`** *(optional)*  
Can be one of `currently-watching`, `plan-to-watch`, `completed`, `on-hold`, `dropped`.
- **`privacy`** *(optional)*  
Can be one of `public`, `private`.  
Making an entry private will hide it from public view.
- **`rating`** *(optional)*  
Can be one of `0`, `0.5`, `1`, `1.5`, `2`, `2.5`, `3`, `3.5`, `4`, `4.5`, `5`.  
Setting it to the current value or `0` will remove the rating.
- **`sane_rating_update`** *(optional)*  
Can be one of `0`, `0.5`, `1`, `1.5`, `2`, `2.5`, `3`, `3.5`, `4`, `4.5`, `5`.  
Setting it to `0` will remove the rating.
This should be used instead of `rating` if you don't want to unset the rating when setting it to its current value.
- **`rewatching`** *(optional)* 
Can be true or false.
- **`rewatched_times`** *(optional)* Number of rewatches.  
Can be `0` or above.
- **`notes`** *(optional)* Personal notes.
- **`episodes_watched`** *(optional)* Number of watched episodes.  
Can be between `0` and the total number of episodes.  
If equal to total number of episodes, `status` should be set to `completed`.
- **`increment_episodes`** *(optional)*  
If set to `true`, increments watched episodes by one.  
If used along with `episodes_watched`, provided value will be incremented.

#### Response

Returns `200 OK` or `201 Created` if succeeds, `401 Unauthorized` if authentication token is invalid, `500 Internal Server Error` or **Invalid JSON Object** otherwise.

Returns a [library entry object](API-v1-Structures#library-entry-object).

## Library – Remove entry

    POST /libraries/{id}/remove

This method requires authentication.

#### Parameters

- **`id`** *(required)* Can be an anime ID or slug.
- **`auth_token`** *(required)* [User authentication](#user--authenticate) token.

#### Response

Returns `201 Created` if succeeds, `401 Unauthorized` if authentication token is invalid, `500 Internal Server Error` otherwise.

Returns `true`.

## User – Authenticate

    POST /users/authenticate

#### Parameters

- **`username`** *(optional)*
- **`email`** *(optional)*
- **`password`** *(required)*

Note that you don't need to send both `username` and `email`. Either will suffice.

#### Response

Returns `201 Created` if succeeds, `401 Unauthorized` otherwise.

Returns user's authentication token as a JSON string (i.e. in double quotes). This token must be used as the `auth_token` parameter for methods that require authentication.

You can decode the returned token using a [JWT](https://jwt.io/ "JWT") library and use the `sub` section in the payload as an UID for the requested user.

## User – Get information

    GET /users/{username}

#### Parameters

- **`username`** *(required)*

#### Response

Returns `200 OK` if succeeds, **Invalid JSON Object** otherwise.

Returns a [user object](API-v1-Structures#user-object).

## User – Get activity feed

    GET /users/{username}/feed

#### Parameters

- **`username`** *(required)*

#### Response

Returns `200 OK` if succeeds, **Invalid JSON Object** otherwise.

Returns an array of [story objects](API-v1-Structures#story-object).

## User – Get favorite anime

    GET /users/{username}/favorite_anime

#### Parameters

- **`username`** *(required)*

#### Response

Returns `200 OK` if succeeds, `500 Internal Server Error` otherwise.

Returns an array of [anime objects](API-v1-Structures#anime-object). Each anime object will additionally include `fav_rank` and `fav_id` values. See [favorite object](API-v1-Structures#favorite-object) for more information.