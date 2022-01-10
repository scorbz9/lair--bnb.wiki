# API-Routes
# <strong>Users:</strong>
* ```POST /api/users ``` - User signup
* ```GET /api/users/:userId ``` - A logged in user can view their my jingles list.

# <strong>Jingles:</strong>
* ``` GET /api/ ``` - A user can view a list of all jingles
* ``` GET /api/jingles/:jingleId ``` - A user can view a single jingle
* ``` POST /api/users/:userId/jinglelists/:jingleListId ``` - A user can add a jingle to a jinglelist
* ``` DELETE /api/users/:userId/jinglelists/:jingleListId/jingles/:jingleId``` - A user can remove a jingle from a jinglelist

# <strong>Jingle List:</strong>
* ``` GET /api/users/:userId/jinglelists/:jingleListId ``` - A logged in user can view a specific jingle list.
* ``` POST /api/users/:userId/jingleLists ``` - A logged in user can create a new jingle list.
* ``` DELETE /api/users/:userId/jingleLists/:jingleListId ``` A logged in user can delete a jingle list they own.

# <strong>Reviews:</strong>
* ``` GET /api/jingles/:jingleId/reviews ``` - A user can view all reviews for a single jingle.
* ``` POST /api/jingles/:jingleId/reviews ``` - A logged in user can create a review for a single jingle.
* ``` PATCH /api/jingles/:jingleId/reviews/:reviewId ``` - A logged in user can edit a review if it belongs to them. (BONUS /OPTIONAL)
* ``` DELETE /api/jingles/:jingleId/reviews/:reviewId ``` - A logged in user can delete a review if it belongs to them.