### users
* **GET /api/users** - shows all the current user's photos
* **POST /api/users** - signs up a user

### session

* **POST /api/session**	- login a user
* **DELETE /api/session** - logout a user

### photos

* **GET /api/photos** - shows all photos
* **GET /api/photos/:id** - shows a specific photo
* **POST /api/photos** - creates a photo
* **PATCH /api/photos/:id** - edits a photo
* **DELETE /api/photos/:id** - deletes a photo
* **GET /api/users/:user_id/photos** - shows all the user's photos

### albums
* **GET /api/users/:user_id/albums** - shows all the user's albums
* **GET /api/albums/:id** - shows the specific album the user has
* **POST /api/users/:user_id/albums** - creates an album
* **PATCH /api/albums/:id** - edits an album
* **DELETE /api/albums/:id** - deletes an album

### comments
* **POST /api/photos/:photo_id/comments** - creates a new comment
* **PATCH /api/comments/:id** - edits a user comment
* **DELETE /api/comments/:id** - deletes user's comment

### tags
* **GET /api/users/:user_id/tags** - shows all the user's tags
* **POST /api/tags** - creates a tag
* **DELETE /api/tags/:id** - deletes tag

### photo_albums
* **POST /api/photo_album/album_id/photo_id** - puts a photo in album
* **DELETE /api/photo_album/album_id/photo_id** - deletes photo in album

### tagged_photos
* **POST /api/tagged_photos/photo_id/tag_id** - creates a tag to that photo
* **DELETE /api/tagged_photos/album_id/photo_id** - deletes a tag to that photo