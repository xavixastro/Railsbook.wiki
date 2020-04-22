# Railsbook Database Schema

### `Users`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `email`              | string             | not null, indexed, unique          |
| `password_digest`    | string             | not null                           |
| `session_token`      | string             | not null, indexed, unique          |
| `first_name`         | string             | not null                           |
| `last_name`          | string             | not null                           |
| `birthdate`          | date               | not null                           |
| `genre`              | string             | not null                           |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


### `Profiles`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `owner_id`           | integer            | not null, indexed, foreign key     |
| `current_city`       | string             | not null                           |
| `hometown`           | string             | not null                           |
| `about`              | string             |                                    |
| `workplace`          | string             |                                    |
| `education`          | string             |                                    |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |
   
* `owner_id` references `users`
* index on `owner_id`


### `Posts`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `profile_id`         | integer            | not null, indexed, foreign key     |
| `author_id`          | integer            | not null, indexed, foreign key     |
| `content`            | string             | not null                           |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* `profile_id` references `profiles`
* `author_id` references `users`
* index on `profile_id`
* index on `author_id`


### `Comments`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `post_id`            | integer            | not null, indexed, foreign key     |
| `user_id`            | integer            | not null, indexed, foreign key     |
| `content`            | string             | not null                           |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* `post_id` references `posts`
* `user_id` references `users`
* index on `post_id`
* index on `user_id`


### `Likes`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `post_id`            | integer            | not null, indexed, foreign key     |
| `user_id`            | integer            | not null, indexed, foreign key     |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* `post_id` references `posts`
* `user_id` references `users`
* index on `[:post_id, :user_id], unique: true`


### `Friendships`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `userA_id`           | integer            | not null, indexed, foreign key     |
| `userB_id`           | integer            | not null, indexed, foreign key     |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* `userA_id` references `users`
* `userB_id` references `users`
* index on `[:userA_id, :userB_id], unique: true`

### `Requests`

| column name          | data type          | details                            |
| :------------------- | :----------------- |:---------------------------------- |
| `id`                 | integer            | not null, primary key              |
| `user_id`            | integer            | not null, indexed, foreign key     |
| `requester_id`       | integer            | not null, indexed, foreign key     |
| `created_at`         | datetime           | not null                           |
| `updated_at`         | datetime           | not null                           |

* `user_id` references `users`
* `requester_id` references `users`
* index on `[:user_id, :requester_id], unique: true`




