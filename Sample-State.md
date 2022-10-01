# Sample State

```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "nonny",
                email: "nonny@gmail.com",
            },
            2: {
                id: 2,
                username: "lonny",
                email: "lonny@gmail.com",
            },
            3: {
                id: 3,
                username: "konny",
                email: "konny@gmail.com",
            }
        },
        items: {
            1: {
                id: 1,
                name: "Smart tv",
                price: "130",
                description: "Smart TVs, sometimes called connected TVs, connect to your home's internet network."
            },
            2: {
                id: 2,
                name: "iPhone 15",
                price: "800",
                description: "Apple newest iPhone, has 5 cameras in the back, 2 cameras in the front."
            },
            3: {
                id: 3,
                name: "Bluetooth speaker",
                price: "80",
                description: "Bluetooth able wireless rich bass speaker"
            }
        },
        cart_item: {
            1: {
                id: 1,
                user_id: 2,
                item_id: 1,
                quantities: 1,
            },
            2: {
                id: 2,
                user_id: 1,
                item_id: 2,
                quantities: 1,
            },
            3: {
                id: 3,
                user_id: 5,
                item_id: 3,
                quantities: 1,
            }
        },
        favorite: {
            1: {
                id: 1,
                user_id: 1,
                item_id: 1,
            },
            2: {
                id: 2,
                user_id: 2,
                item_id: 3,
            },
            3: {
                id: 3,
                user_id: 3,
                item_id: 4,
            },
        },
    },
    ui: {
        modalOpen: true
    },
    session: { 
        currentUser: 3
    },
    errors: {
        userError: ["Incorrect username/password combination"],
    }
}
```