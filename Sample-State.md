```js 
  {
    entities: {
      users: {
        1: {
          id: 1,
          username: "John Doe",
          email: "john@example.com",
          password: "**********",
          session_token: "**********"
        },
        2: {
          id: 2,
          username: "Jane Smith",
          email: "jane@example.com",
          password: "**********",
          session_token: "**********"
        }
      },
      cart: {
        1: {
          id: 1,
          item_id: 1,
          user_id: 1,
          quantity: 2
        },
        2: {
          id: 2,
          item_id: 2,
          user_id: 1,
          quantity: 1
        }
      },
      items: {
        1: {
          id: 1,
          name: "Tire Pump",
          price: 25.99,
          category: "Outdoors",
          description: "Fill you tires/sports equipment when needed"
        },
        2: {
          id: 2,
          name: "Computer Mouse",
          price: 39.99,
          category: "Electronics",
          description: "Great for desktop or even laptops!"
        }
      },
      reviews: {
        1: {
          id: 1,
          title: "Fine product, didn't last long",
          body: "Tire pump was good at first then slowly wore down, not working anymore",
          rating: 2.5,
          user_id: 1,
          item_id: 1
        },
        2: {
          id: 2,
          title: "Great Mouse!",
          body: "Use it at my job, excellent for productivity",
          rating: 4,
          user_id: 2,
          item_id: 2
        }
      }
    },

    ui: {
        loading: true/false,
        modal: true/false
      },
      errors: {
        login: ["Password must be a least 6 characters in length"],
      },
      session: { currentUserId: 2 }
    }
```