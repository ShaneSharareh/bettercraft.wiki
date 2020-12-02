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
| name        | string    | not null                      |
| description | text      | not null                      |
| price       | string    | not null                      |
| user_id     | integer   | not null, indexed             |
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |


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
| user_id     | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |