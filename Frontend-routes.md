### Home page
* /
    - Splash
        - Navbar
          - image
        - footer

### Sessions
* /login
    - A New Session form
* /signup
    - A New User Form

### Photos
* /photofeed
    - PhotoIndex
        - view all photos
* /photos/:photoId
    - PhotoShow
        - view a particular photo
* /photos/:photoId/edit
    - PhotoFrom
        - edit a photo

### Albums
* /users/:userId/albums
    - AlbumIndex
        - view users album
* /users/:userId/albums/:albumId
    - PhotoIndexItem
        - view user photo's in album
* /users/:userId/albums/:albumId/edit
    - AlbumForm
        - edit a user album

### Tags
* /tags/:tagId
    - PhotosIndex
        - view all photos with tag
