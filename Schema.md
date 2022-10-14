# Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indesed, unique |
| `created_at`      | datetime  | not null                  |
| `update_at`       | datetime  | not null                  |

- index on `name, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- `has_one cart`
- `has_many favorites`
- `has_many reviews`

## `items`

| column        | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `price`       | float     | not null              |
| `description` | text      | not null              |
| `department`  | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- `has_many reviews`
- `has_many favorites`

## `orders`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, foreign_key          |
| `item_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |


- `has_many items`
- `belongs_to user`

## `cart`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `item_id`     | integer   | not null, foreign key          |
| `quantity`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `belongs_to user`
- `has_many items`

## `favorite`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `item_id`     | integer   | not null, foreign key          |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `belongs_to user`
- `belongs_to item`

## `reviews`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `user_id`     | integer   | not null, foreign key |
| `item_id`     | integer   | not null, foreign key |
| `title`       | string    | not null              |
| `body`        | text      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

- `belongs_to user`
- `belongs_to item`

