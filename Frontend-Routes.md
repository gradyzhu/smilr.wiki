## Component Hierarchy

* `Root`
  * `App`
    * `NavBar`
    * `Main`
    * `Footer`

## Front End Routes
The following routes, defined in App, will render components between `NavBar` and `Footer`.

### General

* `/`
  * `Splash`

### Session

* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`

### Photos

* `/upload`
  * `UploadForm`
    * Uploads a photo.
* `/photos/`
  * `PhotosIndex`
    * Shows all photos on website, renders many `PhotosIndexItem`
* `/photos/:photoId`
  * `PhotoView`
    * Shows a specific photo.
* `/photos/:photoId/edit`
  * `PhotoForm`
    * Edits a specific photo.

### Albums

* `/users/:userId/albums`
  * `AlbumsIndex`
    * renders many `AlbumIndexItem`
* `/albums/:albumId`
  * `AlbumIndexItem`
    * renders many `PhotoIndexItem`
* `/albums/:albumId`
  * `AlbumIndexItem`
    * renders many `PhotoIndexItem`

### Tags

* `/tags/:tagId`
  * `PhotosIndex`
    * renders many `PhotosIndexItem`
    * view all photos with specific tag

