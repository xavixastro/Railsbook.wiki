# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### `users`
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `profiles`
* GET /api/profiles/:id - returns relevant profile information
* POST /api/profiles - creates a profile
* PATCH /api/profiles/:id - edit a profile

### `posts`
* GET /api/posts - returns relevant posts (filtered by data/params)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

### `comments`
* GET /api/posts/:post_id/comments - returns all comments of a post
* POST /api/posts/:post_id/comments - add a comment to a post
* PATCH /api/comments/:id - edit a comment
* DELETE /api/comments/:id - delete a comment

### `likes`
* GET /api/posts/:post_id/likes - returns all likes of a post
* POST /api/posts/:post_id/likes - like a post
* DELETE /api/likes/:id - unlike a post

### `requests`
* POST /api/requests/ - send a friend request
* DELETE /api/requests/:id - delete a friend request

### `friendships`
* POST /api/friendships/ - friend
* DELETE /api/friendships/:id - unfriend