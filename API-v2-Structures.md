**Warning:** API v2 is under development and subject to change. Use at your own risk!

This document lists the objects returned by [API v2 methods](API-v2-Methods).

### Overview

- [Anime object](#anime-object)

## Anime object

- `id`
- `slug`
- `canonical`
- `english` Can be empty
- `romaji`
- `synopsis` Can be empty.
- `poster_image` URL to poster image.
- `genres` An array of genres.
- `show_type` Can be one of `TV`, `Movie`, `OVA`, `ONA`, `Special`, `Music`.
- `started_airing_date` Date in `YYYY-MM-DD` format.
- `finished_airing_date` Date in `YYYY-MM-DD` format.
- `screencaps` An array of image URLs.
- `youtube_trailer_id`
- `community_rating` Can be a number between `0.0` and `5.0`.
- `age_rating` Can be one of `G`, `PG`, `PG13`, `R17+`, `R18+`.
- `episode_count` Total number of episodes.
- `episode_length` Length of an episode in minutes.

```json
{
  "anime": {
    "id": 6589,
    "titles": {
        "canonical": "Sword Art Online",
        "english": "",
        "romaji": "Sword Art Online"
    },
    "slug": "sword-art-online",
    "synopsis": "In the near future, a Virtual Reality Massive Multiplayer Online Role-Playing Game (VRMMORPG) called Sword Art Online has been released where players control their avatars with their bodies using a piece of technology called Nerve Gear. One day, players discover they cannot log out, as the game creator is holding them captive unless they reach the 100th floor of the game's tower and defeat the final boss. However, if they die in the game, they die in real life. Their struggle for survival starts now...\r\n(Source: Crunchyroll)",
    "started_airing_date": "2012-07-08",
    "finished_airing_date": "2012-12-23",
    "youtube_video_id": "Wv8u5bY8Now",
    "age_rating": "PG13",
    "episode_count": 25,
    "episode_length": 23,
    "show_type": "TV",
    "poster_image": "https://static.hummingbird.me/anime/poster_images/000/006/589/large/6589.jpg?1408458818",
    "community_rating": 3.77640041890572,
    "genres": [
      "Action",
      "Adventure",
      "Fantasy",
      "Romance",
      "Game"
    ],
    "screencaps": [
      "https://static.hummingbird.me/gallery_images/images/000/004/232/thumb/4232.jpg?1375602398",
      "https://static.hummingbird.me/gallery_images/images/000/004/233/thumb/4233.jpg?1375602400",
      "https://static.hummingbird.me/gallery_images/images/000/004/234/thumb/4234.jpg?1375602401",
      "https://static.hummingbird.me/gallery_images/images/000/004/235/thumb/4235.jpg?1375602402",
      "https://static.hummingbird.me/gallery_images/images/000/004/236/thumb/4236.png?1375602403",
      "https://static.hummingbird.me/gallery_images/images/000/004/237/thumb/4237.jpg?1375602404"
    ]
  }
}