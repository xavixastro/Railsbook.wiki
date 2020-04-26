## Frontend Routes
Our components are organized as follows:

* `Root`
  * `App`
    * `NavBar`(if logged in)
    * (main component goes here)

The following routes, defined in App, will render under `NavBar`.

* `/`
  * `LoginBar`
  * `SignupForm`
* `/feed`
  * `PostForm`
  * `FeedPostIndex`
    * `PostIndexItem`
      * `PostContent`
      * `CommentIndex`
      * `CommentForm`
* `/users/:userId`
  * `ProfileBanner`
    * `CoverPhoto`
    * `ProfilePhoto`
    * `ProfileNavBar`
  * `ProfileInfo`
  * `FriendIndex`
    * `FriendIndexItem`
  * `PostForm`
  * `ProfilePostIndex`
    * `PostIndexItem`
      * `PostContent`
      * `CommentIndex`
      * `CommentForm`
