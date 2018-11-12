# Backend Routes

## HTML
* `GET / StaticPagesController#root`

## API Endpoints (**May change if I merge users and artists - will talk with you about this in our meeting**
* `users`
  * `GET /api/users`
  * `POST /api/users` - sign up/create account
* `session`
  * `POST /api/session` - login user
  * `DELETE /api/session` - logout user
* `artists`
  * `GET /api/artists` - returns limited artist info for search bar
  * `GET /api/artists/:artist_id` - returns profile and albums for artist
* `albums`
  * `GET api/albums` - returns limited album info for search bar
  * `POST API/albums` - creates album
* `artists/albums`
  * `POST /api/artists/albums` - creates album
  * `GET /api/artists/albums` - returns albums by given artist
* `songs`
  * `GET /api/songs/:album_id` - returns songs for given album
  * `POST /api/songs` - creates song

