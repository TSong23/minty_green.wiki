# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `stocks`
| column name          | data type | details                        |
|:---------------------|:---------:|:--------------------------|
| `id`                 | integer   | not null, primary key       |
| `ticker`             | string    | not null, indexed, unique |
| `price`             | float    | not null |
| `created_at`         | datetime  | not null                   |
| `updated_at`         | datetime  | not null                   |

+ `user_id` references `users`

## `deposits`
| column name          | data type | details                        |
|:---------------------|:---------:|:--------------------------|
| `id`                 | integer   | not null, primary key       |
| `value`             | float    | not null |
| `user_id`             | integer   | not null, indexed, unique |
| `created_at`         | datetime  | not null                   |
| `updated_at`         | datetime  | not null                   |

+ `user_id` references `users`




## `Transactions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `stock_id`         | integer   | not null, indexed, foreign key|
| `num_shares`   | integer    | not null|
| `price`   | float   | not null|
| `type`         |  string  | not null|
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `[:stock_id], unique: true`
+ index on `[:user_id], unique: true`


## `watchlists`
| column name | data type | details |
|:--|:--:|:---|
|`id`|`integer`|not null, primary key |
|`user_id`|integer|not null, indexed, foriegn key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `[:user_id], unique: true`
+ has_many `watchlist_items`


## `watchlist_items`
| column name | data type | details |
|:--|:--:|:---|
|`id`|`integer`|not null, primary key |
|`watchlist_id`|integer|not null, indexed, foriegn key|
|`stock_id`|integer|not null, indexed, foriegn key|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ serves as joins table via has_many through
+ index on `[:watchlist_id], unique: true`
+ index on `[:stock_id], unique: true`
+ belongs_to `watchlist`