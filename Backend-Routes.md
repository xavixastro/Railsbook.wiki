# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### `users`
* POST /api/users - sign up

### `session`
* POST /api/session - log in
* DELETE /api/session - log out

### `posts`
* GET /api/posts - returns relevant posts (filtered by data/params)
* GET /api/posts/:id - returns post
* POST /api/posts - creates a post
* PATCH /api/posts/:id - edit a post
* DELETE /api/posts/:id - remove a post

### `comments`
* POST /api/posts/post_id/comments - add a comment
* PATCH /api/comments/:id - edit a comment
* DELETE /api/comments/:id - delete a comment

### `likes`
* POST /api/posts/:post_id/likes - like a post
* DELETE /api/posts/:post_id/likes - unlike a post

### `requests`
* POST /api/requests/ - send a friend request
* DELETE /api/requests/:id - delete a friend request

### `friendships`
* POST /api/friendships/ - friend
* DELETE /api/friendships/:id - unfriend