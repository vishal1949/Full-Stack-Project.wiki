```js
{
    entities{
        users{
            1:{
                id:1,
                email: "johndoe@gmail.com",
                firstName: "john",
                lastName: "doe",
                sessionToken: "asfby121bjkbd3",
                createdAt: "1/1/2019 5pm",
                updatedAt: "2/2/2019 6pm"
            },
            2:{
                id:1,
                email: "someone@gmail.com",
                firstName: "some",
                lastName: "one",
                sessionToken: "dkfjhdgao313ohkj",
                createdAt: "1/2/2019 5pm",
                updatedAt: "2/3/2019 6pm"
            }
        },
        listings{
            1:{
                ownerId: 2,
                title: "Beautiful house with views",
                address: "123 address ave",
                city: "San Francisco",
                state: "CA",
                zipCode: 94132,
                numRooms: 3,
                numBathrooms: 2,
                available: true,
                price: 100,
                description: "Fancy house with a lot of windows to look out at the view",
                privateRoom: false,
                house: true,
                washer: true,
                dryer: true,
                parking: true,
                tv: true,
                wifi: true,
                ac: true,
                kitchen: true,
                createdAt: "1/2/2019 5pm"
            },
            2:{
                ownerId: 1,
                title: "Beautiful house with views",
                address: "123 street ave",
                city: "San Francisco",
                state: "CA",
                zipCode: 94132,
                numRooms: 4,
                numBathrooms: 3,
                available: true,
                price: 200,
                description: "Fancy house with a lot of windows to look out at the view",
                privateRoom: false,
                house: true,
                washer: true,
                dryer: true,
                parking: true,
                tv: true,
                wifi: true,
                ac: true,
                kitchen: true,
                createdAt: "1/3/2019 5pm"
            }
        },
        photos{
            1:{
                id: 1
                listingId: 2,
                imageUrl: 'something.com',
                title: "First Pic",
                createdAt: "1/3/2019 5pm,"
                updatedAt: "2/3/2019 6pm"
            },
           2:{
                id: 2
                listingId: 2,
                imageUrl: 'somethingelse.com',
                title: "Second Pic",
                createdAt: "1/4/2019 5pm",
                updatedAt: "2/4/2019 6pm"
            },
       bookings{
            1:{
                listingId: 2,
                renterId: 1,
                startDate: 6/6/2019
                endDate: 6/7/2019
                numGuests: 3
                createdAt: "2/3/2019 7pm"
            },
            2:{
                listingId: 1,
                renterId: 2,
                startDate: 8/6/2019
                endDate: 8/7/2019
                numGuests: 4
                createdAt: "2/3/2019 8pm"
            }
        },
        reviews{
            1:{  
                listingId: 1,
                userId: 1,
                body: "loved it, the views were amazing",
                starReview: 5,
                createdAt: "7/7/2019",
                updatedAt: "7/7/2019",
            },
            2:{  
                listingId: 2,
                userId: 2,
                body: "hated it no views",
                starReview: 2,
                createdAt: "8/7/2019",
                updatedAt: "8/7/2019",
            }
        },
        session:{ currentUser: 1 },
        errors: {
                usersErrors: {},
                bookingErrors: {},
                listingErrors: {},
                reviewErrors: {}
        }
    }
}

```