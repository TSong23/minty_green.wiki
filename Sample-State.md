```js
{
  entities: {
    stocks: {
      1: {
        id: 1,
        ticker: "TSLA",
        price: 100         
      },
      2: {
        id: 2,
        ticker: "AMZN",
        price: 100,
      },
      3: {
        id: 3,
        ticker: "MSFT",
        price: 100,
      }
    },
    users: {
      11: {
        id: 11,
        username: "Ray Dalio",
        portfolio: [1, 3],
        watchlist: [1],
        accountbalance: 100000   
      },
      25: {
        id: 25,
        username: "Warren Buffett",
        portfolio: [2],
        watchlist: [1],
        accountbalance: 100000
      },
    },
    watchlists: {
      1: {
        user_id: 1
      }
    },
    watchlist_items: {
      1: {
        watchlist_id: 1,
        stock_id: 1
      }
    },
    transactions: {
      1: {
        user_id: 1,
        stock_id: 2,
        num_shares: 1,
        price: 100.00,
        type: sell
      }
    },
    watchlist_items: {
      1: {
        watchlist_id: 1,
        stock_id: 1
      }
    },
    deposits: {
      1: {
        user_id: 1,
        value: 50,000
      }
    },
  },

  ui: {
    loading: true/false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    search: ["Stock does not exist"]
  },

  session: { currentUserId: 25 }
}
```