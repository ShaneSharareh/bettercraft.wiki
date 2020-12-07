# Backend Routes
***
# HTML
***
* ```GET / StaticPagesController#root```
# API Endpoints
***

 ### users
***

* ```GET /api/user``` - returns the user info
* ```POST /api/user``` - sign up a new user

 ### session
***

* ```POST /api/session``` - log in a user
* ```DELETE /api/session``` - log out a user

### products
***

* ``` GET /api/products``` - returns all products
* ``` GET /api/products/:id``` - returns a product
* ``` POST /api/products``` - creates a new product(bonus)
* ``` PATCH /api/products/:id``` - edits a product(bonus)
* ``` DELETE /api/product/:id``` - removes a product(bonus)

### reviews
***

* ``` GET /api/reviews``` - returns all reviews
* ``` GET /api/review/:id``` - returns a review
* ``` POST /api/reviews``` - creates a new review
* ``` PATCH /api/reviews/:id``` - edits a review
* ``` DELETE /api/reviews/:id``` - removes a review


### carts
***

* ``` GET /api/user:id/cart_id``` - returns all products in card
* ``` POST /api/user:id/cart_id/product:id/``` - adds a new product
* ``` DELETE /api/user:id/cart_id/product:id``` - removes an removes a product
