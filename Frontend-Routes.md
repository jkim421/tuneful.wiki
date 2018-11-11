# Frontend Routes

Root Components:
* Root
  * App
    * NavBar
    * Body
    * Footer

Body Routes:
* `/`
  * `Home`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:user_id`
  * `ProfileSidebar`
  * `AlbumIndex`
* `/users/:user_id/follows`
  * `FollowIndex`
* `/albums/:album_id`
  * `ProfileSidebar`
  * `AlbumDetail`
* `/albums/new`
  * `AlbumForm`