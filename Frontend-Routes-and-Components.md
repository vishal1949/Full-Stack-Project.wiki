Frontend Routes and Components
* `Root`
  * `App`
    * `NavBar`
    * ( Main Component Here )
    * `Footer`

Routes that are rendered between `NavBar` and `Footer`
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/listings`
  * `listingIndex`
    * `listingIndexItem`
    * `Map`
* `/listings/new`
  * `ListingForm`
* `/listings/:listingId`
  * `ListingShow`
  * `Booking`
  * `Map`
  * `Reviews`
    * `ReviewItem`
  * `Photos`
    * `PhotoItem`
* `/listings/:listingId/edit`
  * `ListingForm`
* `/bookings`
  * `BookingIndex`
    * `BookingIndexItem`
    * `BookingForm`
