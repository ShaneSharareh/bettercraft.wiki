# Backend Routes
***
# HTML
***
* ```GET / StaticPagesController#root```
# API Endpoints
***

 ### users
***

* ```GET /api/users/:id``` - returns the user info
* ```POST /api/users/``` - sign up a new user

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
* ``` DELETE /api/products/:id``` - removes a product(bonus)

### reviews
***

* ``` POST /api/products/:product_id/reviews``` - creates a new review
* ``` PATCH /api/reviews/:id``` - edits a review
* ``` DELETE /api/reviews/:id``` - removes a review


### carts