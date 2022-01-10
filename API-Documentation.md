# API-Routes
# <strong>Users:</strong>
* ```POST /api/users``` - User signup
* ```POST /api/session``` - User login
* ```GET /api/session``` - Restore user session
* ```POST /api/session/demo``` - Demo user login

# <strong>Spots:</strong>
* ```GET /``` - A user can view a list of spots available for booking
* ```GET /spots``` - A host can view a list of their own spots
* ```GET /spots/:spotId``` - A user can view information for a particular spot
* ```POST /spots/:spotId``` - A user can become a host and register their own spot
* ```PUT /spots/:spotId``` - A host can edit information for their own spots
* ```DELETE /spots/:spotId``` - A host can delete their own spots

# <strong>Bookings:</strong>
* ```GET /bookings``` - A logged in user can view their current bookings
* ```POST /bookings``` - A logged in user can create a booking for a particular spot
* ```PUT /bookings``` A logged in user can edit their bookings
* ```DELETE /bookings``` A logged in user can delete their bookings

# <strong>Reviews:</strong>
* ```GET /spots/:spotId/reviews``` - A logged in user can view a list of reviews for a particular spot
* ```POST /spots/:spotId/reviews``` - A logged in user can create a review for a particular spot
* ```PUT /spots/:spotId/reviews/:reviewId``` - A logged in user can edit their reviews
* ```DELETE /spots/:spotId/reviews/:reviewId``` - A logged in user can delete their reviews