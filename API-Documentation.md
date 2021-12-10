# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Reviews
* A logged-in user may delete one of their own Reviews, removing it from the list of visible Reviews without causing a refresh/redirect.

  * DELETE /api/reviews/:id

# JinglesList
* A logged-in user can add or remove a Jingle or Review with visible confirmation without causing a refresh/redirect.

  * POST /api/fauxtweets/:id/likes
  * POST /api/fauxcomments/:id/likes
  * DELETE /api/fauxtweets/:id/likes 
  * DELETE /api/fauxcomments/:id/likes