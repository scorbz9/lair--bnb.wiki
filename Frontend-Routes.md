## User-facing routes
## ``` /login```
##  Log in page
 This page displays a log in form

* ```GET /login ```
* ```POST /api/session```

## ``` /signup ```
 This page displays a signup form.

## Sign up page
* ``` GET /signup ```
* ``` POST /api/users```

## ```/```
This page displays information regarding available bookings, as well as a navbar with search and login/signup or logout buttons. 
* ```GET / ```
* ```POST /api/session```
* ``` DELETE /api/session```

## ```/spots/:spotId```
A user can view information for a particular spot.

* ```GET /jingles/:jingleId```
* ```POST /users/:userId/jingleLists```
* ```POST /users/:userId/jingleLists/:jingleListsId```


## ``` /users/:userId/```
A logged in user can view, create and delete their jinglelists, remove jingles from their jinglelist, and post/delete reviews of jingles. A logged in user can edit their review (BONUS), as well as view a navigation bar with a logout button. 

* ```GET /users/:userId/jingleLists/:jingleListId```
* ```POST /users/:userId/jingleLists```
* ```DELETE /users/:userId/jingleLists/:jingleListId```
* ```DELETE /users/:userId/jingleLists/:jingleListId/jingles/:jingleId```
* ```DELETE /users/:userId/jingles/:jingleId/reviews/:reviewId```
* ```POST /users/:userId/jingles/:jingleId/reviews/:reviewId```
* ```PUT /users/:userId/jingles/:jingleId/reviews/:reviewId```

