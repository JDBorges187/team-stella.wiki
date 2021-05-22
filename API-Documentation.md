# API Documentation

## Users

### `GET /api/users/`
 * Authenticates user on every page

### `POST /api/users/login`
 * Takes the form with user credentials and validates it against the information stored in the database
 * { email: 'valid@email.co', password: 'password'}

### `POST /api/users/signup`
 * Takes the form with user credentials and creates a new user in the database
 * { first_name: 'First Name', last_name: 'Last Name', email: 'email@email.com', password: 'password', confirm_password: 'password'}

## `GET /api/users/logout`
 * Logs out the user

## Products

### `GET /api/products`
 * Returns entire product list

### `GET /api/products/:id`
 * Returns product details for a single product matching the product id.

## Orders

### `POST /api/orders`
 * Creates a new order
 * `{ productId: qty, productId: qty
 }`














