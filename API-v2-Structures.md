**Warning:** API v2 is under development and subject to change. Use at your own risk!

This document lists the objects returned by [API v2 methods](API-v2-Methods).

### Overview

- [Anime object](#anime-object)

## Anime object

- `id`
- `slug`
- `canonical_title`
- `english_title` Can be emmpty
- `romaji_title`
- `synopsis` Can be empty.
- `poster_image` URL to poster image.
- `genres` An array of genres.
- `type` Can be one of `TV`, `Movie`, `OVA`, `ONA`, `Special`, `Music`.
- `started_airing` Date in `YYYY-MM-DD` format.
- `finished_airing` Date in `YYYY-MM-DD` format.
- `screencaps` An array of image URLs.
- `youtube_trailer_id`
- `community_rating` Can be a number between `0.0` and `5.0`.
- `age_rating` Can be one of `G`, `PG`, `PG13`, `R17+`, `R18+`.
- `episode_count` Total number of episodes.
- `episode_length` Length of an episode in minutes.

```json
{
  "id": 21,
  "slug": "neon-genesis-evangelion",
  "canonical_title": "Neon Genesis Evangelion",
  "english_title": "Neon Genesis Evangelion",
  "romaji_title": "Shinseiki Evangelion",
  "synopsis": "In the year 2015, the Angels, huge, tremendously powerful, alien war machines, appear in Tokyo for the second time. The only hope for Mankind's survival lies in the Evangelion, a humanoid fighting machine developed by NERV, a special United Nations agency. Capable of withstanding anything the Angels can dish out, the Evangelion's one drawback lies in the limited number of people able to pilot them. Only a handful of teenagers, all born fourteen years ago, nine months after the Angels first appeared, are able to interface with the Evangelion. One such teenager is Shinji Ikari, whose father heads the NERV team that developed and maintains the Evangelion. Thrust into a maelstrom of battle and events that he does not understand, Shinji is forced to plumb the depths of his own inner resources for the courage and strength to not only fight, but to survive, or risk losing everything. \r\n(Source: AniDB)",
  "poster_image": "http://static.hummingbird.me/anime/poster_images/000/000/021/large/NGEHB.jpg?1389915305",
  "genres": [
    "Action",
    "Drama",
    "Sci-Fi",
    "Psychological",
    "Dementia",
    "Mecha"
  ],
  "type": "TV",
  "started_airing": "1995-10-03",
  "finished_airing": "1996-03-27",
  "screencaps": [
    "http://static.hummingbird.me/gallery_images/images/000/003/349/thumb/3349.png?1375601283",
    "http://static.hummingbird.me/gallery_images/images/000/003/350/thumb/3350.png?1375601284",
    "http://static.hummingbird.me/gallery_images/images/000/003/351/thumb/3351.png?1375601286",
    "http://static.hummingbird.me/gallery_images/images/000/003/352/thumb/3352.png?1375601287"
  ],
  "youtube_trailer_id": "7asS4G6sXGU",
  "community_rating": 4.15641150201164,
  "age_rating": "R17+",
  "episode_count": 26,
  "episode_length": 24
}
```