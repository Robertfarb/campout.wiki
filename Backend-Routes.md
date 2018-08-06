# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
`users`
  * `POST /api/users/` - signup

`session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout

`listings`
  * `GET /api/listings` - fetch listings for search
  * `GET /api/listings/:id` - fetch a listing

`bookings`
  * `POST /api/bookings/` - create a booking
  * `GET /api/bookings` - fetch a user's bookings
  * `DELETE /api/bookings/:id` - delete a booking
  * `PATCH /api/bookings/:id` - update a booking

`reviews`
  * `POST /api/reviews/` - create a review
  * `GET /api/reviews/:id` - fetch a review
  * `DELETE /api/reviews/:id` - delete a review
  * `PATCH /api/reviews/:id/edit` - update a booking