## User-facing routes
/login
Log in page
This page displays a log in form

GET /login
POST /login
/signup
This page displays a signup form.

## Sign up page
GET /signup
POST /signup

## /
This page displays a list of jingles, as well as a navigation bar with login/signup or logout buttons. 

GET /jingles/:jingleId

## /jingles/:jingleId
A user can see the information about the review of a single jingle and other jingle info (lyrics/about), as well as a navigation bar with login/signup or logout buttons.
A logged in user can add this jingle to their jingle list.

GET /jingles/:jingleId
POST /users/:userId/jingleLists
POST /users/:userId/jingleLists/:jingleListsId


# /users/:userId/
A logged in user can see their lists of jingles and jinglelists. 
A logged in user can create and delete jinglelists
A logged in user can remove jingles from their jinglelists.
A logged in user can post or delete reviews of jingles.
as well as a navigation bar with a logout button. 


