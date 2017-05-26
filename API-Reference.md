Hummingbird's API lets applications retrieve information about anime and manage users' libraries. 
This reference document will help developers integrate Hummingbird with their own desktop, mobile and web applications.

Currently there are two different versions of the API in use:

## API v1 (Deprecated)

This is the stable API that is already implemented in many applications. It is recommended to use API v1 for any long-running projects. Minor additions or bug fixes can be made, but all these changes are guaranteed to be backwards compatible.

### [Methods](API-v1-Methods)

+ Anime
    - [Get metadata by ID](API-v1-Methods#anime--get-metadata-by-id)
    - [Search by title](API-v1-Methods#anime--search-by-title)
+ Library
    - [Get all entries](API-v1-Methods#library--get-all-entries)
    - [Add/Update entry](API-v1-Methods#library--addupdate-entry)
    - [Remove entry](API-v1-Methods#library--remove-entry)
+ User
    - [Authenticate](API-v1-Methods#user--authenticate)
    - [Get information](API-v1-Methods#user--get-information)
    - [Get activity feed](API-v1-Methods#user--get-activity-feed)
    - [Get favorite anime](API-v1-Methods#user--get-favorite-anime)

### [Structures](API-v1-Structures)

- [Anime object](API-v1-Structures#anime-object)
- [Library entry object](API-v1-Structures#library-entry-object)
- [Library entry rating object](API-v1-Structures#library-entry-rating-object)
- [Favorite object](API-v1-Structures#favorite-object)
- [User object](API-v1-Structures#user-object)
- [User object (mini)](API-v1-Structures#user-object-mini)
- [Story object](API-v1-Structures#story-object)
- [Substory object](API-v1-Structures#substory-object)

## API v2 (Deprecated)

This is the new version of the Hummingbird API that will provide a lot more information than API v1 once it's finished. Note that anything under API v2 is subject to change. Use at your own risk. 

### [Methods](API-v2-Methods)

- [Get metadata by ID](API-v2-Methods#anime--get-metadata-by-id)

### [Structures](API-v2-Structures)

- [Anime object](API-v2-Structures#anime-object)

## Technical notes

### Identifiers

Each anime entry in Hummingbird's database has a unique ID and a human-friendly slug. In most cases, IDs and slugs can be used interchangeably. Note that while IDs are static, slugs may change over time.

### Responses

All methods will return `application/json` bodies. If a request results in an error, its response body will be a JSON object explaining the reason:

```json
{
  "error": "Invalid credentials"
}
```

## Resources

- [API category @ Hummingbird Forums](http://forums.hummingbird.me/category/dev/api)
- [Hummingbird API v1 @ Mashape](https://www.mashape.com/vikhyat/hummingbird-v1) *(outdated)*
- [Hummingbird API v2 @ Mashape](https://www.mashape.com/vikhyat/hummingbird-v2) *(outdated)*