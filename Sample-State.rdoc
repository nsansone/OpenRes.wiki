{
    entities: {
        restaurants: {
            1: {
                id: 1,
                name: 'Shake Shack',
                review_ids: [1, 2]
            },
            2: {
                id: 2,
                name: 'Cibo',
                review_ids: [3]
            }
        },
        users: {
            1: {
                id: 1,
                email: 'nicole@nicole.com',
                fname: 'Nicole',
                lname: 'Nicole'
            },
            2: {
                id: 2,
                email: 'sansone@sansone.com',
                fname: 'Sansone',
                lname: 'Sansone'
            }
        },
        reviews: {
            1: {
                id: 1,
                user_id: 1,
                restaurant_id: 1,
                rating: 5,
                body: 'good'
            }
            2: {
                id: 2,
                user_id: 2,
                restaurant_id: 1,
                rating: 4,
                body: 'i had a nice time'
            },
            3: {
                id: 3,
                user_id: 1,
                restaurant_id: 2,
                rating: 3,
                body: 'i'll go back b/c it's close'
            }
        },
        reservations: {
            1: {
                id: 1,
                user_id: 1,
                restaurant_id: 1,
                party_size: 1,
                date: '07/28/2019',
                time: '8:00PM'
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Invalid Credentials"]
        reservationForm: ["Time slot already booked", "Invalid date/time]
    },
    session: {
        id: 1,
        email: 'nicole@nicole.com'
        fname: 'Nicole'
    }
}
