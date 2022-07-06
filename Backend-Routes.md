# Backend Routes

## HTML Routes
* `GET /` - `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns user info of displayed review and for User Search feature
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns information for a particular user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/businesses` - returns business info for Business Search and Filter feature
* `GET /api/businesses/:id` - returns information for a particular business

### `reviews`
* `GET /api/reviews/:id` - returns info for a particular review
* `GET /api/businesses/:id/reviews` - returns all reviews for a particular business
* `POST /api/businesses/:id/reviews` - create a review
* `PATCH /api/reviews/:id` - update a review
* `DELECT /api/reviews/:id` - delete a review
