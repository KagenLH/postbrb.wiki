# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Applaud

* A logged-in user can clap or un-clap a story or comment with visible confirmation without causing a refresh/redirect.
  
  * `PATCH /api/stories/:id/applaud`
  * `POST /api/stories/:id/:commentId/applaud`
  * `PATCH /api/stories/:id/applaud/undo`
  * `DELETE /api/stories/:id/applaud`

## Follow/UnFollow another user

* A logged-in user can follow or unfollow another user with visible confirmation without causing a refresh/redirect.
  
  * `PATCH /api/users/:id/follow`
  * `PATCH /api/users/:id/follow/undo`

## Comment

* `POST /api/stories/:id/comment`  
* `DELETE /api/stories/:id/comment`
* `PATCH /api/stories/:id/comment/applaud`  
* `PATCH /api/stories/:id/comment/applaud/undo`
