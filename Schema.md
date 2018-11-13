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
| `location`      | string    | not null                  |
| `picture_url`   | string    |                           |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |

## `songs`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `name`          | string    | not null, indexed         |
| `artist_id`     | integer   | not null, indexed, foreign key |
| `album_id`      | integer   | not null, foreign key     |
| `track_number`  | integer   | not null                  |
| `stream_url`    | string    | not null                  |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `[:album_id, track_number], unique: true`

## `albums`
| column name     | data type | details                   |
|     :---        |    :--    |   :---                    |
| `id`            | integer   | not null, primary key     |
| `artist_id`     | integer   | not null, indexed, foreign key |
| `name`          | string    | not null, indexed         |
| `genres`        | array     | not null                  |
| `release_date`  | datetime  | not null                  |
| `description`   | string    |                           |
| `cover_url`     | string    | not null                  |
| `downloadable?` | string    | default: true             |
| `created_at`    | datetime  |                           |
| `updated_at`    | datetime  |                           |
* index on `artist_id`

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