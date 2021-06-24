# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Claps

* A logged-in user can clap or un-clap a story or comment with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/stories/:id/claps`
  * `POST /api/stories/:id/:commentId/claps`
  * `DELETE /api/stories/:id/:commentId/claps`
  * `DELETE /api/stories/:id/claps`

## Follow/UnFollow another user

* A logged-in user can follow or unfollow another user with visible confirmation without causing a refresh/redirect.
  
  * `POST /api/follow/:id/`
  * `DELETE /api/follow/:id/`
