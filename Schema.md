## `Users`
 
|  `column_name`  | `data_type`|  `details`
|---------------|----------|----------------------------|
| `id`            | bigint   | not null, primary key      |
| `username`      | string   | not null, indexed, unique  |
| `email`         | string   | not null, indexed, unique  |
| `password`      | string   | not null                   |
| `session_token` | string   | not null, indexed, unique  |
| `created_at`    | datetime | not null                   |
| `updated_at`    | datetime | not null                   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique true`
* `has_many items`
* `has_many reviews`

## `cart`

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary_key |
| item_id     | bigint    | not null              |
| user_id     | bigint    | not null              |
| quantity    | integer   | not null              |
| `created_at`    | datetime | not null           |
| `updated_at`    | datetime | not null           |

* `belongs_to user`
* `belongs_to items`
* `foreign_key from cart to item table`
* `foreign_key from cart to user table`

## `items`

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary_key |
| name        | string    | not null              |
| price       | float     | not null              |
| category    | string    | not null              |
| description | text      | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`has_many reviews`


## `Reviews`

| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary_key |
| title       | string    | not null              |
| body        | text      | not null              |
| rating      | float     | not null              |
| user_id     | integer   | not null              |
| item_id     | integer   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `belongs_to user`
* `belongs_to item`
* `foreign_key from reviews to user table`
* `foreign_key from reviews to item table`



