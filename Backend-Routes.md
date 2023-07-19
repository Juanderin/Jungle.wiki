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
* `GET /api/users/user_id/cart` - returns a specific users cart 
* `POST /api/users/user_id/cart` - adds an item to the cart
* `PATCH /api/cart/item_id` - edit an item in the cart 
* `DELETE /api/cart/item_id` - delete an item in the cart 


## `reviews`
* `GET api/items/item_id/reviews`  - get reviews for a particular item
* `POST /api/items/item_id/reviews` - add a review for a particular item
* `PATCH /api/reviews/review_id` - edit a review 
* `DELETE /api/reviews/review_id` - delete a review

