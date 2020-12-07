## **```users```**
| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id ```             | integer   | not null, primary key     |
|```email ```           | string    | not null, indexed, unique |
|``` username```        | string    | not null, indexed, unique |
|``` password_digest``` | string    | not null                  |
|``` session_token```   | string    | not null, indexed, unique |
|``` created_at```      | datetime  | not null                  |
|``` updated_at```      | datetime  | not null                  |
* index on ```username```, unique: true
* index on ```email```, unique: true
* index on ```session_token```, unique: true
* has many products to be sold(from ```products``` table)

## **```products```**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
|```id```           | integer   | not null, indexed, primary key |
|```name```         | string    | not null, indexed,             |
|```description```  | text      | not null                       |
|``` price```       | string    | not null                       |
|``` seller_id```   | integer   | not null, indexed, foreign key |
|``` created_at```  | datetime  | not null                       |
|``` updated_at```  | datetime  | not null                       |
* index on ```seller_id```
* belongs to seller(from the ```users``` table)
* has many carted_products(from the ```carted_items``` table) 
* has many reviews(from the ```reviews``` table)

## **```reviews```**
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
|```product_id```  | integer   | not null, indexed, foreign key |
|```reviewer_id``` | integer   | not null, indexed, foreign key |
|```body```        | text      | not null                       |
|```created_at```  | datetime  | not null                       |
|```updated_at```  | datetime  | not null                       |
* index on ```reviewer_id```
* index on ```product_id```, 
* belongs to a reviewer(from the ```users``` table)
* belongs to a product(from the ```products``` table)

## **```carted_items```**
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
|```id```           | integer   | not null, primary key          |
|```cart_id```      | integer   | not null, indexed, foreign key |
|``` product_id```  | integer   | not null, indexed, foreign key |
|``` created_at```  | datetime  | not null                       |
|``` updated_at```  | datetime  | not null                       |

* index on ```cart_id``` 
* index on ```product_id```
* belongs to a cart(from ```carts``` table)
* belongs to a product(from ```products``` table)

## **```carts```**
|       column name | data type | details                        |
|-------------------|-----------|--------------------------------|
|```id```           | integer   | not null, primary key          |
|``` user_id```     | integer   | not null, indexed, foreign key |
|``` quantity```    | integer   | not null,                      |
|``` created_at```  | datetime  | not null                       |
|``` updated_at```  | datetime  | not null                       |
* index on ```user_id```, unique: true
* has many carted_productes (from ```carted_items```)
* belongs to a buyer(from the ```users``` table)