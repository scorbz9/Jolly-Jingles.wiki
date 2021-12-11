# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

# Jingles
  * GET /api/users/:userId/jingleLists
  * POST /api/users/:userId/jingleLists/:jingleListId
  *
# JingleLists
* A logged-in user may add/delete a jingle from a JingleList, adding/removing it from the list of visible Jingles without causing a refresh/redirect.

  * GET /api/users/:userId/jingleLists/:jingleListId
  * POST /api/users/:userId/jingleLists
  * DELETE /api/users/:userId/jinglesLists/:jingleListId

# Reviews
* A logged-in user can add/edit a Review.

  * POST /api/reviews/:id
  * PUT /api/reviews/:id