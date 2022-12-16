# Postgres Database Schema


`users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint    | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has many reviews
* has many funnys
* has many usefuls
* has many cools

`reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| body        | string    | not null, limit: 1500          |
| business_id | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on [:user_id, :business_id], unique: true
* author_id references users
* business_id references businesses
* belongs_to author
* belongs_to business

`funnys`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on [:user_id, :review_id], unique: true
* belongs_to review
* belongs_to user


`usefulls`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on [:user_id, :review_id], unique: true
* belongs_to review
* belongs_to user

`cools`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | bigint    | not null, primary key          |
| user_id     | bigint    | not null, indexed, foreign key |
| review_id   | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* index on [:user_id, :review_id], unique: true
* belongs_to review
* belongs_to user

`businessess`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| name        | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* has many reviews
