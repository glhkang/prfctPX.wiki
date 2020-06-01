### `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `photos`
| column name       | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `title`           | string    | not null, indexed     |
| `description`     | string    |                       |
| `category`        | string    | not null              |
| `location`        | string    |                       |
| `photographer_id` | string    | not null, indexed     |
| `archived`        | boolean    | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* `photographer_id` references `users`
* index on `title`
* index on `photographer_id`

### `follows`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `follower_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `follower_id` references `users`
* index on `[:user_id, :follower_id], unique: true`

### `likes`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`   | integer   | not null, indexed, foreign key |
| `photo_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `liker_id` references `users`
* `photo_id` references `photos`
*  index on `[:liker_id, :photo_id], unique:true`

### `comments`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | not null, primary key          |
| `photo_id`            | integer   | not null, indexed, foreign key |
| `commenter_id`        | integer   | not null, indexed, foreign key |
| `parent_commenter_id` | integer   | indexed, foreign key           |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

* `photo_id` references `photos`
* `commenter_id` references `users`
* `parent_commenter_id` references `comments`
* index on `photo_id`
* index on `commenter_id`
* index on `parent_comment_id`

### `users_profile`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `user_id`   | string    | not null, indexed, foreign_key |
| `photo_id`  | string    | not null, indexed, foreign_key |
| `archived`  | boolean    | not null, indexed, foreign_key |

* `user_id` references `users`
* `photo_id` references `photos`
* `archived` references `photos`
* index on `[:user_id, :photo_id], unique: true`
* index on `archived`
