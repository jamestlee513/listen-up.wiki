
## Users
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| firstName      | string      | not null   |
| lastName       | string      | not null   |
| email          | string      | not null, unique   |
| password       | string      | not null   |
| hashedPassword | string      | not null |


## Podcasts
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| title          | string      | not null   |
| hostName       | string      | not null   |
| publisher      | string      |          |
| podcastImage   | string      |          |
| description    | string      |          |
| episodeCount   | integer     | not null |
| duration       | integer     | not null |
| publishedDate  | date        | not null |
| status         | string      |  fk, playlistId |


## Playlists
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key |
| title          | string      | not null   |
| userId         | integer      | not null, fk User.id   |

## PodcastsPlaylistsJoin
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| playlistId     | integer     | not null, fk Playlist.id |
| podcasttId     | integer     | not null, fk Podcast.id  |

## Links
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| URL            | string      | not null,   |
| podcastId      | integer     | not null, fk Podcast.id  |

## Ratings
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| rating         | numeric     |  1-5 |
| userId         | integer     | not null, fk User.id  |
| podcastId      | integer     | not null, fk Podcast.id  |

## Reviews
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| content        | text        |  char limit 5000 |
| userId         | integer     | not null, fk User.id  |
| podcastId      | integer     | not null, fk Podcast.id  |

## ReplysOnReviews
| Column Name    | Data Type   | Details |
| ---------------| ----------- |---------
| id             | integer     | not null, primary key  |
| content        |  text       |   char limit 5000   |
| reviewId       |  integer    |  not null, fk Review.id    |
| userId         |  integer    |  not null, fk User.id    |




