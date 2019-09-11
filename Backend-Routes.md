# Backend Routes

## HTML
* `GET /` `StaticPAgesController#root`

## API Endpoints

### `session`
* `POST /api/session` -login
* `DELETE /api/session` -logout

### `users`
* `GET /api/users` - returns the user information 
* `POST /api/session` - sign up

### `stocks`
* `GET /api/stocks/id` - shows stock chart page
* `GET /api/stocks` - stock search

### `deposits`
* `GET /api/deposits/id` - shows deposit amount
* `GET /api/deposits` - shows past deposits
* `POST /api/deposits` - create deposit

### `transactions`
* `GET /api/transactions` - shows past transactions
* `POST /api/transactions` - create transaction

### `watchlists`
* `GET /api/watchlists` - shows all watchlists by title
* `GET /api/watchlists/id` - returns watchlist
* `POST /api/watchlists` - create new watchlist
* `PATCH /api/watchlists/id` - edit watchlist (create delete watchlist items)
* `DELETE /api/watchlists/id` - delete watchlist

### `watchlist_items`
* `POST /api/stocks/:stock_id/watchlist` - add to a watchlist
* `DELETE /api/watchlists/watchlist_items/stock_id` - delete from a watchlist










