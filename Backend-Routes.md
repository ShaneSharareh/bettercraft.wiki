Backend Routes
HTML
GET / StaticPagesController#root
# API Endpoints

***

## users

***

* ```**GET** /api/users``` - returns the user info
* ```**POST** /api/users``` - sign up a new user


## session

***

* ```**POST** /api/session``` - log in a user
* ```**DELETE** /api/session``` - log out a user

**products**
***

* ``` GET /api/products``` - returns all products
* ``` GET /api/products/:id``` - returns a product
* ``` POST /api/products``` - creates a new product
* ``` PATCH /api/products/:id``` - edits a product
* ``` DELETE /api/product/:id``` - removes a product

**reviews**
***

* ``` GET /api/reviews``` - returns all reviews
* ``` GET /api/review/:id``` - returns a review
* ``` POST /api/reviews``` - creates a new review
* ``` PATCH /api/reviews/:id``` - edits a review
* ``` DELETE /api/reviews/:id``` - removes a review
