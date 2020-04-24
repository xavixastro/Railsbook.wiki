## Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)

The following routes, defined in App, will render under `NavBar`.

* `/`
  * `LoginForm`
  * `SignupForm`
* `/feed`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentIndex`
      * `CommentIndexItem`
* `/users/:userId`
  * `ProfileBanner`
    * `CoverPhoto`
    * `ProfilePhoto`
    * `ProfileNavBar`
  * `ProfileInfo`
    * `Bio`
  * `FriendIndex`
    * `FriendIndexItem`
  * `PostForm`
  * `PostIndex`
    * `PostIndexItem`
      * `CommentIndex`
      * `CommentIndexItem`
