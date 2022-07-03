# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`

## `businesses`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `name`        | string    | not null, indexed, unique |
| `category`    | string    | not null                  |
| `address`     | string    | not null, unique          |
| `city`        | string    | not null                  |
| `state`       | string    | not null                  |
| `zip_code`    | string    | not null                  |
| `lat`         | decimal   | not null                  |
| `long`        | decimal   | not null                  |
| `phone`       | string    | not null                  |
| `hours`       | string    | not null                  |
| `price`       | string    | not null                  |
| `website`     | string    |                           |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

* index on `name, unique: true`
* `has_many reviews`

## `reviews`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `business_id` | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `user_id` references `users`
* `business_id` references `business`
* `belongs_to user`
* `belongs_to business`
