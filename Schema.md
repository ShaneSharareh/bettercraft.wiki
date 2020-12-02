## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## Products

| column name | data type | details                       |
|-------------|-----------|------------------------------ |
| id          | integer   | not null, indexed primary key |
| name        | string    | not null, indexed             |
| description | text      | not null                      |
| image_url   | string    | not null                      |
| price       | string    | not null                      |
| author_id   | integer   | not null, indexed, foreign key|
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |

* index on name, unique: true
* index on author_id


## Shopping Cart

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |




## Reviews

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| product_id  | integer   | not null, indexed, foreign key |
| author_id   | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on author_id
* index on product_id, 


## carted_items

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| product_id  | integer   | not null, indexed, foreign key |
| cart_id     | integer   | not null, indexed, foreign key |
| quantity    | integer   | not null,                      |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


* index on product_id, unique: true
* index on cart_id, unique: true
