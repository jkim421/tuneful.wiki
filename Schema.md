# Database Schema

## `users`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   |           primary key     |
| `username`      | string    | not null, indexed, unique |
| `email`         | string    | not null, indexed, unique |
| `password_digest`| string   | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |

## `artists`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   |           primary key     |
| `user_id`       | integer   | not null, foreign key     |
| `name`          | string    | not null, indexed         |
| `bio`           | string    |                           |
| `location`      | string    |                           |
| `picture_url`   | string    |                           |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |

## `songs`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `title`         | string    | not null, indexed         |
| `album_id`      | integer   | not null, foreign key     |
| `track_num`     | integer   | not null                  |
| `stream_url`    | string    |                           |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `[:album_id, track_number], unique: true`

## `albums`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `artist_id`     | integer   | not null, indexed, foreign key |
| `title`         | string    | not null, indexed         |
| `genre_id`      | integer   | not null, foreign key     |
| `release_date`  | datetime  |                           |
| `description`   | string    |                           |
| `cover_url`     | string    |                           |
| `downloadable`  | boolean   | default: true             |
| `featured`      | boolean   | default: false            |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `artist_id`
* index on `featured`

## `genres`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `name`          | string    | not null, indexed         |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `name`

## `album_comments`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, indexed, foreign key |
| `album_id`      | integer   | not null, indexed, foreign key |
| `body`          | string    | not null, indexed         |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `user_id`
* index on `album_id`

## `user_follows`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, indexed, foreign key |
| `artist_id`     | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `[:user_id, artist_id], unique: true`

## `user_collection_albums`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `user_id`       | integer   | not null, indexed, foreign key |
| `album_id`      | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `[:user_id, album_id], unique: true`