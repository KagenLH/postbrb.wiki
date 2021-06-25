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

* `GET /user/signup`
* `POST /user/signup`
* `GET /user/login`         Reroutes to log in form 
                         
## `/`

This page displays the five most recent stories and their claps, as well as a navigation bar with login/signup or logout buttons.  Each story can be clicked on to view its specified page.

* `GET /`
* `GET /user/stories`       new page to write a story, user needs to be signed in for access
* `GET /stories/:id`        view that exact story
* `GET /user/login`         log in
* `GET /user/signup`        sign up
* `POST /user/logout`       log out


## `/user/stories`

This page displays a form with which a logged in user can craft a new Story, as well as a navigation bar with login/signup or logout buttons. If the user changes their mind, they can tap cancel and be redirected to the main page.

* `POST /stories` 
* `GET /`                return to home page, cancel button
* `POST /logout`


## `/stories/:id`

This page displays individual stories with associated comments and claps, as well as a navigation bar with login/signup or logout buttons.  If the logged in user owns the story, this page also displays an update and delete button.  Logged in users can clap the story and comments on this page, and can post comments.  The logged in owners of those comments can update or delete them. 

* `GET /user/login`         log in
* `GET /user/signup`        sign up
* `POST /user/logout`       log out
* `GET /`                   return to home

APIs
* `PATCH /stories/:id/follow`
* `PATCH /stories/:id/follow/undo`
* `PATCH /stories/:id/applaud`
* `PATCH /stories/:id/applaud/undo`
* `POST /stories/:id/comment`  
* `DELETE /stories/:id/comment`
* `PATCH /stories/:id/comment/applaud`  
* `PATCH /stories/:id/comment/applaud/undo`


## `/user/:id`

This page displays an individual user with associated stories and followers, as well as a navigation bar with login/signup or logout buttons. The user can go back to the home page by clicking the logo at the top. The user can view the stories or followers by clicking on them from the list. 

* `GET /user/login`                  log in
* `GET /user/signup`                 sign up
* `POST /user/logout`                log out
* `GET /stories/:id`                 view that exact story
* `GET /`                            return to home
* `GET /user/:id` 


## `/user/:id/stories`


