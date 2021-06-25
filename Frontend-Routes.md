# User-facing routes

## `/login`

### Log in page

This page displays a login form

* `GET /user/login`
* `POST /user/login`
* `GET /user/signup`       Reroutes to sign up form 


## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`
* `GET /user/login`         Reroutes to log in form 
                            do we need user/...?
## `/`

This page displays the five most recent stories and their claps, as well as a navigation bar with login/signup or logout buttons.  Each story can be clicked on to view its specified page.

* `GET /`
* `GET /stories`       new page to write a story
* `GET /stories/:id`   view that exact story
* `GET /login`
* `GET /signup`
* `POST /logout`

## `/Stories`

This page displays a form with which a logged in user can craft a new Story, as well as a navigation bar with login/signup or logout buttons. If the user changes their mind, they can tap cancel and be redirected to the main page.

* `POST /stories`
* `GET /login`
* `GET /signup`          dont think we need this since user is already logged in 
* `POST /logout`
* `POST /follow`
* `POST /applaud`
* `POST /applaud/undo`

## `/stories/:id`

This page displays individual stories with associated comments and claps, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the story, this page also displays an update and delete button.  Logged in users can clap the story and comments on this page, and can post comments.  The logged in owners of those comments can update or delete them.

* `GET /fauxtweets/:id`
* `POST /fauxtweets/:id/fauxlikes`
* `DELETE /fauxtweets/:id/fauxlikes`
* `POST /fauxtweets/:id/fauxcomments`
* `DELETE /fauxtweets/:id/fauxcomments`

## `/users/:id`

this page displays 
