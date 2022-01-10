## User-facing routes

## ```Navbar```
 Available on all pages. For logged out users, contains links to login and signup. For logged in users, contains links to become a host page and a profile dropdown containing links to 'My Bookings' and 'My Spots' and a logout button.

* ```GET /```
* ```GET /login```
* ```GET /signup```
* ```DELETE /api/session```
* ```GET /host```
* ```GET /bookings```
* ```GET /spots```

##  ```GET /login``` - Log in page
 This page displays a log in form.

* ```POST /api/session```
* ```POST /api/session/demo```

## ```GET /signup``` - Sign up Page
 This page displays a signup form.

* ```POST /api/users```

## ```GET /host``` - Become a host page
 This page displays a form that allows the user to register their own spot for bookings.

* ```POST /spots```

## ```GET /``` - Splash page
 This page displays spots available for booking.

* ```GET /spots/:spotId```

## ```GET /spots```
 This page displays information for the logged in host's registered spots. A logged in host can update or delete their spots.

* ```PUT /spots/:spotId```
* ```DELETE /spots/:spotId```

## ```GET /spots/:spotId``` - Spot information page
 This page allows a user to view information and reviews for a particular spot. Logged in users can create bookings, as well as create, update, and delete reviews.

* ```POST /bookings```
* ```POST /spots/:spotId/reviews```
* ```PUT /spots/:spotId/reviews/:reviewId```
* ```DELETE /spots/:spotId/reviews/:reviewId```

## ```GET /bookings``` - Logged in user's current bookings page
 This page allows a logged in user to view, update, and delete their current bookings.

* ```PUT /bookings/:bookingId```
* ```DELETE /bookings/:bookingId```

