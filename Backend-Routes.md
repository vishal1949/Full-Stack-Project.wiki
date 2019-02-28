## HTML

***

* `GET /` `StaticPagesController#root`

## API Endpoints
***
### `users` 
* `POST /api/users` - signs up a user
* `GET /api/users/:user_id` - shows the current user

### `sessions`
* `POST /api/session` - for logging in a user
* `DELETE /api/session` - for logging out a user

### `listings`
* `GET /api/listings` - shows all the listings
* `GET /api/listings/:listing_id` - show a single listing
* `POST /api/listings` - create a new listing
* `PATCH /api/listings/:listing_id` - update a listing
* `DELETE /api/listings/:listing_id` - delete a listing

### `bookings`
* `GET /api/bookings` - get all the bookings for the current user
* `POST /api/listings/:listing_id/bookings` - create a booking on a listing
* `PATCH /api/bookings/:booking_id` - edit/update a booking
* `DELETE /api/bookings/:booking_id` - delete a booking

### `reviews`
* `POST /api/listings/:listing_id/reviews` - post a review on a listing
* `PATCH /api/reviews/:review_id` - edit/update a review

### `photos`
* `POST /api/listings/:listing_id/photos` - post a photo on a listing
