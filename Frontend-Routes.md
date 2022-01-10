## User-facing routes

## Navbar
 Available on all pages. For logged out users, contains links to login and signup. For logged in users, contains links to become a host page and a profile button with user info and logout button.

* ```GET /login```
* ```GET /signup```
* ```DELETE /api/session```
* ```GET /host```

##  ```/login``` - Log in page
 This page displays a log in form.

* ```POST /api/session```
* ```POST /api/session/demo```

## ```/signup``` - Sign up Page
 This page displays a signup form.

* ```POST /api/users```

## ```/host``` - Become a host page
 This page allows a user to register their own spot

* ```POST /spots```

## ```/``` - Splash page
 This page displays information regarding available bookings.

* ```GET /spots/:spotId```

## ```/spots/:spotId``` - Spot information view
A user can view information for a particular spot.

* ```POST /bookings```
* ```POST /spots/:spotId/reviews```
* ```PUT /spots/:spotId/reviews/:reviewId```
* ```DELETE /spots/:spotId/reviews/:reviewId```

## ```/bookings``` - Logged in user's current bookings view
A logged in user can view, create and delete their jinglelists, remove jingles from their jinglelist, and post/delete reviews of jingles. A logged in user can edit their review (BONUS), as well as view a navigation bar with a logout button. 

* ```GET /users/:userId/jingleLists/:jingleListId```
* ```POST /users/:userId/jingleLists```
* ```DELETE /users/:userId/jingleLists/:jingleListId```
* ```DELETE /users/:userId/jingleLists/:jingleListId/jingles/:jingleId```
* ```DELETE /users/:userId/jingles/:jingleId/reviews/:reviewId```
* ```POST /users/:userId/jingles/:jingleId/reviews/:reviewId```
* ```PUT /users/:userId/jingles/:jingleId/reviews/:reviewId```

