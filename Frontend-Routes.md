## User-facing routes
## ``` /login```
##  Log in page
 This page displays a log in form

* ```GET /login ```
* ```POST /login```

## ``` /signup ```
 This page displays a signup form.


## Sign up page
* ``` GET /signup ```
* ``` POST /signup```

## ``` /```
This page displays a list of jingles, as well as a navigation bar with login/signup or logout buttons. 
* ```GET / ```
* ```GET /jingles/:jingleId```
* ``` POST /logout ```

## ```/jingles/:jingleId```
A user can see the information about the review of a single jingle and other jingle info (lyrics/about), as well as a navigation bar with login/signup or logout buttons. A logged in user can add this jingle to their jingle list.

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






