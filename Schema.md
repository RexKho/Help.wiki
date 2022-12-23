# Postgres Database Schema


`users`
| column_name       | data_type   | details                   |
|-------------------|-------------|---------------------------|
| `id`              | bigint      | not null, primary key     |
| `username         | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed, unique |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has many reviews
* has many funnys
* has many usefuls
* has many cools

`reviews`
| column_name   |  data_type |  details                         |
|---------------|------------|----------------------------------|
| `id`          | bigint     | not null, primary key            |
| `body`        | string     | not null, limit: 1500            |
| `business_id` | integer    | not null, indexed, foreign key   |
| `author_id`   | integer    | not null, indexed, foreign key   |
| `created_at`  | datetime   | not null                         |
| `updated_at`  | datetime   | not null                         |
* index on [:user_id, :business_id], unique: true
* author_id references users
* `business_id` references the `businesseses` table
* `author_id` references the `authors` table


`funnys`
| column_name   |  data_type  |  details                         |
|---------------|-------------|----------------------------------|
| `id`          | bigint      | not null, primary key            |
| `user_id`     | bigint      | not null, indexed, foreign key   |
| `review_id`   | integer     | not null, indexed, foreign key   |
| `created_at`  | datetime    | not null                         |
| `updated_at`  | datetime    | not null                         |
* index on [:user_id, :review_id], unique: true
* belongs_to review
* `user_id` references the `users` table
* `review_id` references the `reviews` table


`usefulls`
| column_name  |  data_type  |  details                         |
|--------------|-------------|----------------------------------|
| `id`         | bigint      | not null, primary key            |
| `user_id`    | bigint      | not null, indexed, foreign key   |
| `review_id`  | integer     | not null, indexed, foreign key   |
| `created_at` | datetime    | not null                         |
| `updated_at` | datetime    | not null                         |
* index on [:user_id, :review_id], unique: true
* `user_id` references the `users` table
* `review_id` references the `reviews` table

`cools`
| column_name   |  data_type  |  details                         |
|---------------|-------------|----------------------------------|
| `id`          | bigint      | not null, primary key            |
| `user_id`     | bigint      | not null, indexed, foreign key   |
| `review_id`   | integer     | not null, indexed, foreign key   |
| `created_at`  | datetime    | not null                         |
| `updated_at`  | datetime    | not null                         |
* index on [:user_id, :review_id], unique: true
* `user_id` references the `users` table
* `review_id` references the `reviews` table

`businessess`
| column_name   |  data_type  |  details                |
|---------------|-------------|-------------------------|
| `id`          | bigint      | not null, primary key   |
| `name`        | string      | not null                |
| `created_at`  | datetime    | not null                |
| `updated_at`  | datetime    | not null                |
* has many reviews
