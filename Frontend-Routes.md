# Frontend Routes

Root Components:
* `Root`
  * `App`
    * `Header` - home or narrow
    * `Content`
    * `Footer` - home or narrow

Routes and Components for `Content`:
* `/`
  * `Landing`
    * `Featured`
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