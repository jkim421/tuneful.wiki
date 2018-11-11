# Frontend Routes

Root Components:
* `Root`
  * `App`
    * `NavBar`
    * `Body`
    * `Footer`

Routes:
* `/`
  * `Landing`
    * `Features`
    * `NewNotable`
    * `Discover`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:user_id`
  * `ProfileSidebar`
  * `AlbumIndex`
* `/users/:user_id/collection`
  * `CollectionIndex`
* `/albums/:album_id`
  * `ProfileSidebar`
  * `AlbumDetail`
* `/albums/new`
  * `AlbumForm`