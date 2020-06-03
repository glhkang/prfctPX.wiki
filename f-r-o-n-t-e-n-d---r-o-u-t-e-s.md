### Components
* `Root`
     * `App`
          * `NavBar`
          * `Main Component`
          * `Footer`
### Routes
The following routes will render components between `navbar` and `footer`:
* `/`
     * `Splash`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/:userid`
     * `UsersProfile`
          * `FollowIndex`
     * `PhotoIndex`
          * `PhotoIndexItem`
* `/photos/new`
     * `PhotoUploadForm`
* `/photos/:photoid/edit`
     * `PhotoEditForm`
* `/photos/:photoid`
     * `PhotoShow`
          * `LikeIndex`
          * `CommentIndex`
          * `CommentForm`
