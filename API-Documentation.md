## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: GET
  * URL: /api/session
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "address": "1500 Hornblend Street",
        "city":"San Diego",
        "state":"CA"
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/session
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com"
      } 
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  <!--!!START SILENT -->
  * Method: POST
  * URL: /api/users
  <!--!!END -->
  <!--!!ADD -->
  <!-- * Method: ? -->
  <!-- * URL: ? -->
  <!--!!END_ADD -->
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password",
      "address": "1500 Hornblend Street",
      "city":"San Diego",
      "state":"CA"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com"
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Validation error",
      "message": "Validation error",
      "errors": {
          "email": "email must be unique"
      },
    }
    ```
* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```
## PRODUCTS
### Get all Products

Returns all of the products 

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/products/all
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "products": [{
        "id": 1,
        "seller": 1,
        "name": "Parmesan",
        "description": "Good for grating",
        "price": 5.00,
        "category":"Topping",
        "origin":("San Diego","CA"),
        "review_length":500,
        "rating_total":2500,
        "preview":www.cheeseimage.com, 
        "available":10  
        }]
    }
    ```

### Get Product Details based on Product ID
Returns Product Details

* Require Authentication: False
* Request
  * Method: GET
  * URL: /api/products/<int:id>
  * Body: none

* Successful Response 
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "product": {
        "id": 1,
        "seller": 1,
        "name": "Parmesan",
        "description": "Good for grating",
        "price": 5.00,
        "category":"Topping",
        "origin":("San Diego","CA"),
        "reviews":[...],
        "images":[...],
        "available":10  
        }
    }
    ```

### Create a Product

Creates and returns a new product.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/products/new
  * Headers:
    * Content-Type: _______
  * Body:
    ```json
    {
      "name": "Mozzarella",
      "description": "Melty melty cheese",
      "category": "Pizza",
      "price": 10.00
      "available": 20
    }
    ```
    The category property should only allow ...

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: 
  * Body:

    ```json
    {
      "product": {
        "id": 1,
        "seller": 1,
        "name": "Mozzarella",
        "description": "Melty melty cheese",
        "price": 10.00,
        "category":"Pizza",
        "origin":("San Diego","CA"),
        "reviews":[...],
        "images":[...],
        "available":20  
        }
    }
    ```
## Wishlist

### Get Wishlist

Returns the current user's wishlist.

* Require authentication: True
* Request
  * Method: GET
  * URL: /api/wishlist/current
  * Body: None
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "wishlist": [
        {
          "id": 1,
          "name": "Parmesan",
          "description": "Good for grating",
          "price": 5.00,
          "category": "Topping"
          // ... other product fields
        }
        // ... other products in wishlist
      ]
    }
    ```

### Add to Wishlist

Adds a product to the current user's wishlist.

* Require authentication: True
* Request
  * Method: POST
  * URL: /api/wishlist/add/<int:id>
  * Body: None
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Item added to wishlist"
    }
    ```
* Error Response: Item Already Exists
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Item already exists in wishlist"
    }
    ```
* Error Response: Product Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Product not found"
    }
    ```

### Remove from Wishlist

Removes a product from the current user's wishlist.

* Require authentication: True
* Request
  * Method: DELETE
  * URL: /api/wishlist/remove/<int:id>
  * Body: None
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Item removed from wishlist"
    }
    ```
* Error Response: Product Not Found
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Product not found"
    }
    ```
* Error Response: Item Not in Wishlist
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "message": "Item not in wishlist"
    }
    ```
