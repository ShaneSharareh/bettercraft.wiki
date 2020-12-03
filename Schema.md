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
* has many buyers(src: Buyers) 
* has many sellers to buy(src: Sellers) 


## Buyers(joins)
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| buyer_id        | integer   | not null, primary key     |
| product_id      | integer   | not null, indexed         |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* belongs to buyer(src: User) 
* belongs to product(src: Product) 



## Sellers(joins)
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| seller_id       | integer   | not null, primary key     |
| product_id      | integer   | not null, indexed         |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* belongs to seller(src: User) 
* belongs to product(src: Product) 


## Products

| column name | data type | details                       |
|-------------|-----------|------------------------------ |
| id          | integer   | not null, indexed primary key |
| name        | string    | not null, indexed             |
| description | text      | not null                      |
| price       | integer   | not null                      |
| author_id   | integer   | not null, indexed, foreign key|
| buyer_id    | integer   | not null, indexed, foreign key|
| created_at  | datetime  | not null                      |
| updated_at  | datetime  | not null                      |

* index on seller_id
* index on buyer_id
* has many buyers(src: Buyer) 
* has one seller(src: Seller)
* has many reviews(Src: Review)

## Reviews

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| product_id  | integer   | not null, indexed, foreign key |
| reviewer_id | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* index on reviewer_id
* index on product_id, 
* belongs to a reviewer(src: User)
* belongs to a product(src : Product)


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
* has many products (src: product)
* belongs to a user(Src: user)