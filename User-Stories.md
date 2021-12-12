# User Stories
## Users
## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, name, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the /signup or /login pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying a list of jingles.
      * So that I can easily log out to keep my information secure.
## Jingles
## View a list of Jingles
* As logged in or logged out user, I want to be able to view a list of jingles.
  * When I'm on the / page:
    * I can view a selection of jingles.
      * So that I can view information for jingles that are new to me and find new jingles to add to my jinglelists.
## View Jingle Information
* As a logged in or logged out user, I want to be able to view information for a given jingle.
  * When I'm on the /jingle/:jingleId page:
    * I can view jingle information and reviews.
      * So that I can learn new information about a given jingle and see what others think about them.
## Add and remove Jingles from JingleLists
* As a logged in user, I want to be able save jingles to a jinglelist.
  * When I'm on the /jingle/:jingleId page:
    * I can save a jingle that I like to a list of saved jingles called a jinglelist.
      * So that I can keep track of the jingles that I like and share them with friends.
* As a logged in user, I want to be able to remove a particular jingle from a jinglelist
  * When I'm on the /users/:userId/jinglelists/:jingleListId/ page:
    * I can remove a jingle that I no longer want on a jinglelist.
      * So that I can remove jingles when I get tired of them.
## JingleLists
## View JingleLists
* As a logged in user, I want to be able to view a list of the jingles that I've previously saved.
  * When I'm on the /users/:userId/jingleLists/:jingleListId:
    * I can view a curated list of jingles.
      * So that I can remember the jingles I've enjoyed as well as share different types of jinglelists with friends.
## Create JingleLists
* As a logged in user, I can create a new jinglelist.
  * When I'm on the /users/:userId/jingleLists:
    * I can create a new jinglelist and give it a name to distinguish it from the default jinglelist.
      * So that I can have jinglelists with particular themes to better organize saved jingles or to share with friends.
## Delete JingleLists
* As a logged in user, I can delete a jinglelist.
  * When I'm on the /users/:userId/jingleLists:
    * I can delete a jinglelist.
      * So that I can get rid of a jinglelist when I no longer want it.
## Reviews
## View Reviews
* As a logged out user, I can view a review from the jingle information page.
 * When I'm on the /jingles/:jingleId:
    * I can view a list of the reviews that have been left by other users.
      * So that I can see what other people think about a given jingle.
* As a logged in user, I can view the reviews I've previously left on saved jingles.
  * When I'm on the /users/:userId/jingleList/:jingleListId:
    * I can view each review that I've previously left for a saved jingle.
      * So that I can read what I've previously thought about a given jingle.
## Create Reviews
* As a logged in user, I can create a review for saved jingle.
  * When I'm on the /users/:userId/jingleList/:jingleListId:
    * I can click a create review button and leave a review for a saved jingle.
      * So that I can record my thoughts on a given jingle and share them with friends.
## Edit Reviews (BONUS)
* As a logged in user, I can edit a given review for saved jingle.
  * When I'm on the /users/:userId/jingleList/:jingleListId/reviews/:reviewId:
    * I can click an edit button and edit what I've previously written for a saved jingle.
      * So that I can update my thoughts on a given jingle if they change and share them with friends.
## Delete Reviews
* As a logged in user, I can delete a given review for saved jingle.
  * When I'm on the /users/:userId/jingleList/:jingleListId/reviews/:reviewId:
    * I can click a delete button and delete what I've previously written for a saved jingle.
      * So that I can get rid of my previous thoughts on a given jingle.