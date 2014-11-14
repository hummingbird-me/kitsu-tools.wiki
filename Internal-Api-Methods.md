All requests are to be made to the following base URL, followed by an endpoint and appropriate parameters:

**Note**: Though this version of the API still works with *http*, it is recommended to use *https*.

    http://hummingbird.me/

### Overview

#### Library

Method | Endpoint | Usage
:-----:|----------|------
`GET` | `/library_entries?user_id={username}` | [Get all entries](#library--get-all-entries)
`POST` | `/library_entries` | [Add entry](#library--add-entry)
`POST` | `/library_entries/{entryId}` | [Update entry](#library--update-entry)

## Library – Get all entries

    GET /library_entries?user_id={username}

#### Parameters

- **`username`** *(required)*

#### Response

Returns `200 OK` if succeeds, `404 Not Found` otherwise.

Returns an array of anime objects and library entry objects.

## Library – Add entry

    POST /library_entries

This method requires authentication.
Auth token and Hummingbird session cookies must be present, as-well as the CSRF token with the appropriate header.

#### Parameters

- **`anime_id`** *(required)*  
The anime id to add.
- **`status`**
Can be one of `Currently Watching`, `Plan to Watch`, `Completed`, `On Hold`, `Dropped`.
- **`private`** *(optional)*  
Can be true or false.
Making an entry private will hide it from public view.
- **`rating`** *(optional)*  
Can be one of `0.5`, `1`, `1.5`, `2`, `2.5`, `3`, `3.5`, `4`, `4.5`, `5`.  
Setting it to the current value will remove the rating.
- **`rewatching`** *(optional)* 
Can be true or false.
- **`rewatch_count`** *(optional)* Number of rewatches.  
Can be `0` or above.
- **`notes`** *(optional)* Personal notes.
- **`episodes_watched`** *(optional)* Number of watched episodes.  
Can be between `0` and the total number of episodes.  
If equal to total number of episodes, `status` should be set to `completed`.
- **`is_favorite`** *(optional)*  
Can be true or false.

#### Response

Returns `200 OK` or `201 Created` if succeeds, `401 Unauthorized` if authentication token is invalid, `500 Internal Server Error` or **Invalid JSON Object** otherwise.

Returns an anime object and a library entry object.

## Library – Update entry

    POST /library_entries/{id}

This method requires authentication.
Auth token and Hummingbird session cookies must be present, as-well as the CSRF token with the appropriate header.

#### Parameters

- **`id`** *(required)*  
The entry id to update.
- **`status`**
Can be one of `Currently Watching`, `Plan to Watch`, `Completed`, `On Hold`, `Dropped`.
- **`private`** *(optional)*  
Can be true or false.
Making an entry private will hide it from public view.
- **`rating`** *(optional)*  
Can be one of `0.5`, `1`, `1.5`, `2`, `2.5`, `3`, `3.5`, `4`, `4.5`, `5`.  
Setting it to the current value will remove the rating.
- **`rewatching`** *(optional)* 
Can be true or false.
- **`rewatch_count`** *(optional)* Number of rewatches.  
Can be `0` or above.
- **`notes`** *(optional)* Personal notes.
- **`episodes_watched`** *(optional)* Number of watched episodes.  
Can be between `0` and the total number of episodes.  
If equal to total number of episodes, `status` should be set to `completed`.
- **`is_favorite`** *(optional)*  
Can be true or false.

#### Response

Returns `200 OK` or `201 Created` if succeeds, `401 Unauthorized` if authentication token is invalid, `500 Internal Server Error` or **Invalid JSON Object** otherwise.

Returns an anime object and a library entry object.