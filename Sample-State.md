```
{
    entities: {
        users: {
            1: {
                id: 1,
                firstName: "Aang",
                lastName: "Avatar",
                email: "appayipyip@email.com"
            },
            2: {
                id: 2,
                firstName: "Katara",
                lastName: "Waterbender"
                email: "mymothersnecklace@email.com"
            },
            3: {
                id: 3,
                firstName: "Zuko",
                lastName: "Prince",
                email: "somuchhonor@email.com"
            }
        },
        businesses: {
            1: {
                id: 1,
                name: "Cabbage Guy's Cabbage Cart",
                category: "Fine Dining",
                address: "123 Cabbage Dr.",
                city: "Omashu",
                state: "EK",
                zip_code: "12345",
                phone: "1234567890",
                price: "$$$",
                website: "mycabbages.com"
            },
            2: {
                id: 2,
                name: "Flameyo's Flamey-Os",
                category: "Fast Food",
                address: "420 Hotman Ave.",
                city: "Imperial City",
                state: "FN",
                zipCode: "34256",
                phone: "4572694396",
                price: "$",
                website: "flameyo.com"
            }
        },
        reviews: {
            1: {
                userId: 1,
                businessId: 1,
                body: "I love this place",
                rating: 5
            },
            2: {
                userId: 3,
                businessId: 2,
                body: "The flamey-os were too flamey yo",
                rating: 3
            },
            3: {
                userId: 2,
                businessId: 2,
                body: "My mother would not have liked this place at all",
                rating: 1
            }
        }
    },
    ui: {
        loading: true/false,
    },
    errors: {
        login: ["Incorrect username/password combination"],
        reviewForm: ["Review body cannot be blank"],
    },
    session: { currentUserId: 2 }
}
```
