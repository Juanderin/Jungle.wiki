## HTML 

* `GET /` - `StaticPagesController#FrontendIndex`


## API Endpoints 

### `user`
* `GET /api/users` - render the login/signup page
* `POST /api/users` - sign up page 


## `session` 
* `GET /api/session` - restore session
* `POST /api/sessin` - log in
* `DELETE /api/session` - log out 


## `cart`
* `GET /api/cart/cart_id` - returns a specific users cart 
* `POST /api/cart/` - adds an item to the cart
* `PATCH /api/cart/cart_id` - edit an item in the cart 
* `DELETE /api/cart/cart_id` - delete an item in the cart 


## `reviews`
* `POST /api/reviews` - add a review for a particular item
* `PATCH /api/reviews/review_id` - edit a review 
* `DELETE /api/reviews/review_id` - delete a review

## `items`
`GET /api/items` - index show page for items
`GET /api/items/items_id` - show page for particular item

