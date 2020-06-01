## HTML
* `GET /`  `StaticPagesController#root`
## API EndPoints
### `users`
* `GET /api/users` - users index
* `GET /api/users/:id` - returns a user
* `POST /api/users` - create new user
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `photos`
* `GET /api/photos` - returns relevant photos
* `GET /api/photos/:id` - returns a photo
* `POST /api/photos` - post a photo
* `PATCH /api/photos/:id` - edit photo's information including: title, description, location
* `DELETE /api/photos/:id` - delete a photo
### `comments`
* `GET /api/photos/:photo_id/comments` - returns all comments pertaining to photo
* `POST /api/photos/:photo_id/comments` - post a comment for a picture
* `DELETE /api/comments/:id` -  remove a comment
### `follows`
* `GET /api/users/:user_id/follow` - follow a user
* `DELETE /api/users/:user_id/follow` - unfollow a user
### `likes`
* `GET /api/photos/:photo_id/likes` - like a photo
* `DELETE /api/photos/:photo_id/likes` - unlike a photo
### `users_profile`
* `POST /api/photos/:photo_id/users_profile/:user_profile_id` - add a photo to user's profile
* `DELETE /api/photos/:photo_id/users_profile/:user_profile_id` - remove a photo to user's profile

Note: `comments` does not have a `PATCH` route because comments will not be editable.