# Users
1. Unregistered/Unauthenticated User
2. Authenticated User (Member)
3. Authenticated User (Seller)

## Sign Up:

* As an unregistered user, I want to sign up for a membership or register as a seller via the sign-up page or modal.
 * On the signup page, 
   * I should be able to enter my email, username, and password.
   * The website should log me in upon successful signup.
   * If I enter invalid data,
       * The website should inform me and repopulate the form with validation errors.
       * So that I can try again without needing to refill forms I entered valid data into.

* As an authenticated User, I should not be able to access the signup page. I should be redirected to the home page if I try to access.

## Login:

* As a registered but unauthenticated user, I should be able to log in via the sign-in page or modal.
  * On the login page,
    * I should be able to enter my email and password.
    * The website should log me in upon successful login and direct me to the home page "/".
  * If invalid data is entered, 
    * The website should inform me and repopulate the form with validation errors for either no match, or incorrect email, so that I can try again without needing to refill forms I entered valid data into.

* As an authenticated User, I should not be able to access the signup page. I should be redirected to the home page if I try to access.
* As an unauthenticated User, I should be able to login as a demo member or a demo seller.


##  Products:

* As a member, I should be able to view products, add products to my cart and/or my wishlist, and complete transactions.
* As a seller, I should be able to view products, add products to my cart and/or my wishlist, complete transactions, and create/update/delete products. I should also be able to access my products and my products only.
* As an unauthenticated User, I should be able to view products, add products to my cart, but cannot complete transaction. If I try to complete a transaction, I will be redirected to the login/signup page

### Product Images:
* All users should be able to view product images.
* As a seller, I should be able to upload images for my product.

##  Wish List:

* As a member and a seller, I should be able to view my wish list.
* As a member and a seller, I should add and delete products from my wish list.
* As an unauthenticated User, I should not be able to access the wish list. If I try to access, I will be redirected to the products page.

##  Reviews:
* All Users should be able to see all reviews for a product.
* As a member, I should be able to create a review for a product and edit/delete that review (BONUS: only to the products that I have purchased).
* As a member, I should be able to access all of my previous reviews.
* As a seller, I should be able to create a review for a product and edit/delete that review BUT I should NOT be able to leave a review on my own product.
* As an unauthenticated User, I should not be able to create a review for a product. If I try to access the create review form, I will be redirected to the product detail page.

###  Review Images:
* All users should be able to view review images.
* As a member and a seller, I should be able to create an image with my review for a product.
* The creation of review images must follow the same constraints as the creation of a review.
* As an unauthenticated user, I should not be able to create a review image for a product. If I try to access the create review form, I will be redirected to the product detail page.

##  Shopping Cart:
* All Users should view all products in their cart.
* All Users should add, remove, and clear products in the cart.
* As a member and a seller, I can complete a transaction to purchase. 
* As an unauthenticated User, I will be redirected to the signup/login page if I try to complete a transaction.

### Cart Persistence:

* As an authenticated User (Member or Seller), I should be able to revisit my cart even after closing my browser and beginning a new session.
* As an unauthenticated User, my cart will be cleared (after a certain amount of time) if I do not login before I close my browser.

## BONUS: Search:
* All Users should be able to search for products.
* All Users should be able to view the search results.

## BONUS: Recommendations:
* All Users can see related products on the product details page.
* Members and Sellers are able receive recommendations based on their previous orders on their home page.

## BONUS: Past Orders/Reorder:
* Authenticated Users (Members and Sellers) should be able to view their past orders.
* Authenticated Users (Members and Sellers) should have an option to re-order their past orders
* As an Unauthenticated User, if I try to access my past orders, I should be redirected to the login/signup page.

## BONUS: Order Status:
* Authenticated Users (Members and Sellers) should be able to view their order status.
* As an Unauthenticated User, if I try to access an order status, I should be redirected to the login/signup page.
