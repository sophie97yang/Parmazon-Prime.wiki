# Users

***

## Sign Up:

***

* As an unregistered user, I want to sign up for a membership or register as a seller via the sign-up page or modal.
* * On the signup page, 
* * * I should be able to enter my email, username, and password.
* * * The website should log me in upon successful signup.
* * If I enter invalid data T
* * * The website should inform me and repopulate the form with validation errors.
* * * So that I can try again without needing to refill forms I entered valid data into.

***

## Login:

***

* As a registered user, I should be able to log in via the sign-in page or modal.
* * On the login page
* * * Users should enter their email and password.
* * * The website should log me in upon successful login and direct me to the home page "/".
* * If invalid data is entered, 
* * * The website should inform me and repopulate the form with validation errors for either no match, or incorrect email.
* * * So that I can try again without needing to refill forms I entered valid data into.

***

## Demo: Member and Seller:

***

* Unregistered user should find a Demo User button on the login page and modal.
* * Clicking on the Demo User button should log in and allow access as a normal user.
* * This allows testing without signing up or logging in and resumes normal functionalities.

***

## Non-Authenticated Users:

***

* * Users not logged in should only view products and reviews and can add to the cart but cannot purchase.

***

##  Products:

***

###  View Products:

***

* * * All users should view all product details including stock and availability.
* * * Users should see related products from the same category.

***

###  Seller Product Management:

* * Sellers should create, update, and delete products.
* * Sellers should see all their posted products.

***

### Product Images:

***

*  View Product Images:
* * All users should view product images.
* * Sellers should upload images for a product.

***

##  Wish List:

***

###  Wish List Management:
* Members should view their wish list.
* Members should add and delete products from their wish list.

***

##  Reviews:

***

###  View Reviews:

***

* All users should view all reviews on a product.
*  Members should view all their reviews.

***

###  Leave and Manage Reviews:

***

* Members can leave a review for a product only if purchased.
* Members can update and delete their reviews if the purchase condition is met.
* Sellers cannot leave a review on their product.

***

###  Review Images:

***

###   View Review Images:
* All users should view review images.
* Members should upload images for a review if they have purchased the product.

***

##  Shopping Cart:

### Cart Operations:

* Users should view all products in their cart.
* Users should add, remove, and clear products in the cart.
* Only members can complete a transaction to purchase.

***

## Cart Persistence:

* Cart should persist between sessions only if the user is authenticated.

## Search:

### Product Search:
* All users should search for products.
* All users should view the search results.

## Recommendations:

### Product Recommendations:
* Users can see related products.
* Members receive recommendations based on their orders.

## Past Orders/Reorder:

### Order History:
* Members should view their past orders.

## Order Status:

### View Order Status:
* Members should view the order status.
