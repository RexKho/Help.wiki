```
javascript
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "peskyRex"
            },
            2: {
                id: 2,
                username: "Verga"
            },
            3: {
                id: 3,
                username: "helpME"
            }
        },
        reviews: {
            1: {
                id: 1,
                body: "this place has amazing balls!",
                authorId: 2,
                businessId: 2
            },
            2: {
                id: 2,
                body: "good",
                authorId: 1,
                businessId: 2
            },
            3: {
                id: 3,
                body: "bad",
                authorId: 1,
                businessId: 1
            }
        },
        businessess {
            1: {
                id: 1,
                name: "Bone Veternarian"
            },
            2: {
                id: 2,
                name: "Balls for All"
            }
        },
        cools {
            1: {
                id: 1,
                userId: 1,
                reviewId: 1
            }
            2: {
                id: 2,
                userId: 2,
                reviewId: 2
            }
        },
        usefulls {
            1: {
                id: 1,
                userId: 1,
                reviewId: 1
            }
            2: {
                id: 2,
                userId: 2,
                reviewId: 2
            }
        },
        funnys {
            1: {
                id: 1,
                userId: 3,
                reviewId: 3
            }
            2: {
                id: 2,
                userId: 3,
                reviewId: 3
            }
        }
    },
    ui: {
        modal: true/false,
        loading: true/false
    },
    errors: {
        login: ["Wrong username and/or password"],
        reviewForm: ["Review format is wrong, please review"]
    },
    session: {currentUserId: 3}
}```
