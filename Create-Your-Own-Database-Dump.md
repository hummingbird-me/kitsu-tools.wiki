The database dump isn't here yet, so in the meantime the following commands will allow you to populate your database and get to work on hummingbird.

## Creating the database
Run the following to create the database and load structure.sql into it to get started:
```
$ bundle exec rake db:create db:structure:load
```

## Gaining administrator access
Create an account with one of the [staff emails](https://github.com/hummingbird-me/hummingbird/blob/123c9169bff29d30ee6c6b37d47b079b5ae29cf1/app/models/user.rb#L214-L221).  The confirmation email should be automatically opened in your default browser; if this fails, you can find it in `tmp/letter_opener`.

## Filling the database
Go to `/kotodama` and enter id numbers from MyAnimeList into the "MAL Import" section to have them created automatically.  Some of the ones with lots of characters and voice actors may time out: if this happens, you can use `bundle exec rails console` and run the following:

```ruby
require 'mal_import'

Anime.create_or_update_from_hash MALImport.new(:anime, 123456).metadata
```
If you want to import Manga, replace all the "anime" with "manga" in that line.

## Editing the database
Go to `/kotodama/rails_admin`.  This will let you edit the database directly.