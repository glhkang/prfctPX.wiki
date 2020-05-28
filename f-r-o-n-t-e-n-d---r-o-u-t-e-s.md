### Components
* `Root`
     * `App`
          * `NavBar`
          * main component
          * `Footer`
### Routes
The following routes will render components between `navbar` and `footer`:
* `/`
     * `Main`
* `/login`
     * `SessionForm`
* `/signup`
     * `SessionForm`
* `/:username`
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
