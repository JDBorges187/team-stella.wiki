# Frontend Routes

## Homepage
* `/`
  * Displays a list of Products

## Login
* `/login`
  * Displays a form for the user to log in. Link to Signup for unregistered users.

## Signup
* `/signup`
  * Displays a form for the user to register. Link to Login for registered users

## Product Detail
* `/products/:id`
  * Displays details for a single item 
  * Displays reviews/ratings
  * Allows user to add item to cart

## Shopping Cart
* `/cart`
  * Displays a list of Products that have been added to cart with quantities and Total
  * Allows user to edit their cart (change qty and/or remove items)
  * Checkout button (will submit order to database)

## Search
* `/search`
  * Product list page with products that match search query.

## Bonus
* `/profile'
  * Allow user to see their profile and recent orders
* `/orders`
  * display recent orders if any
* `/favorites`
  * Product list pages with Users favorite products