```js
{
    entities{
        users{
            1:{
                id:1,
                email: "johndoe@gmail.com",
                first_name: "john",
                last_name: "doe",
                session_token: "asfby121bjkbd3",
                created_at: 1/1/2019 5pm,
                updated_at: 2/2/2019 6pm
            }
            2:{
                id:1,
                email: "someone@gmail.com",
                first_name: "some",
                last_name: "one",
                session_token: "dkfjhdgao313ohkj",
                created_at: 1/2/2019 5pm,
                updated_at: 2/3/2019 6pm
            }
        }
        listings{
            1:{
                owner_id: 2,
                title: "Beautiful house with views",
                address: "123 address ave",
                city: "San Francisco",
                state: "CA",
                zip_code: 94132,
                num_rooms: 3,
                num_bathrooms: 2,
                available: true,
                price: 100,
                description: "Fancy house with a lot of windows to look out at the view",
                private_room: false,
                house: true,
                washer: true,
                dryer: true,
                parking: true,
                tv: true,
                wifi: true,
                ac: true,
                kitchen: true,
                created_at: 1/2/2019 5pm
            }
            2:{
                owner_id: 1,
                title: "Beautiful house with views",
                address: "123 street ave",
                city: "San Francisco",
                state: "CA",
                zip_code: 94132,
                num_rooms: 4,
                num_bathrooms: 3,
                available: true,
                price: 200,
                description: "Fancy house with a lot of windows to look out at the view",
                private_room: false,
                house: true,
                washer: true,
                dryer: true,
                parking: true,
                tv: true,
                wifi: true,
                ac: true,
                kitchen: true,
                created_at: 1/3/2019 5pm
            }
        }
        bookings{
            1:{
                listing_id: 2,
                renter_id: 1,
                start_date: 6/6/2019
                end_date: 6/7/2019
                number_of_guests: 3
                created_at:
            }
            2:{
                listing_id: 1,
                renter_id: 2,
                start_date: 8/6/2019
                end_date: 8/7/2019
                number_of_guests: 4
                created_at:
            }
        }
        reviews{
            1:{  
                listing_id: 1,
                user_id: 1,
                body: "loved it, the views were amazing",
                star_review: 5,
                created_at: 7/7/2019,
                updated_at: 7/7/2019,
            }
            2:{  
                listing_id: 2,
                user_id: 2,
                body: "hated it no views",
                star_review: 2,
                created_at: 8/7/2019,
                updated_at: 8/7/2019,
            }
        }
    }
}

```