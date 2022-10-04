# Backend Routes

## HTML

* `GET /` - `StaticPagesController#root`
***
## API Endpoints

`user`
* `GET /api/users` - returns the user information
* `POST /api/users` - sign up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`items`
* `GET /api/items` - returns relevant items
* `GET /api/item/:id` - returns one item

`cart`
* `POST /api/cart` - create a cart
* `PATCH /api/cart` - edit the cart
* `DELETE /api/:id` - remove favorite


`favorite`
* `POST /api/favorite` - create favorite
* `PATCH /api/favorite` - edit favorite
* `DELETE /api/favorite` - remove favorite
