# User-facing routes

## `/login`

### Log in page

This page displays a login form

* `GET /users/login`
* `POST /users/login`
* `GET /users/signup`       Reroutes to sign up form 


## `/signup`

This page displays a signup form.

### Sign up page

* `GET /users/signup`
* `POST /users/signup`
* `GET /users/login`         Reroutes to log in form 
* `POST /users/login`
                         
## `/` 

This page displays the five most recent stories and their claps, as well as a navigation bar with login/signup or logout buttons.  Each story can be clicked on to view its specified page.

* `GET /`
* `GET /stories/new`       (logged in)
* `GET /stories/:id`        view that exact story
* `GET /users/login`         log in
* `GET /users/signup`        sign up
* `POST /users/logout`       log out referesh 
* `GET /users/:id`

## `/stories/new`

This page displays a form with which a logged-in user can craft a new Story, as well as a navigation bar with a logout button. If the user changes their mind, they can tap cancel and be redirected to the main page.

* `POST /stories` 
* `GET /`                return to home page, cancel button
* `POST /logout`         redirect to homepage 


## `/stories/:id`

This page displays individual stories with associated comments and claps, as well as a navigation bar with login/signup or logout buttons.  If the logged-in user owns the story, this page also displays an update and delete button. Logged in users can clap the story and comments on this page, and can post comments. The logged-in owners of those comments can update or delete them. 

* `GET /users/login`         log in if not logged in
* `GET /users/signup`        sign up if not logged in 
* `POST /users/logout`       log out if logged in 
* `GET /`                     return to home
* `GET /users/:id`
* `GET /stories/:id/edit`


APIs
* `POST /api/users/:id/follow`
* `DELETE /api/users/:id/follow/undo`
* `POST /api/stories/:id/applaud`
* `DELETE /api/stories/:id/applaud/undo`
* `POST /api/stories/:id/comment`  
* `DELETE /api/stories/:id/comment`
* `POST /api/stories/:id/comment/applaud`  
* `DELETE /api/stories/:id/comment/applaud/undo`


## `/stories/:id/edit`

This page displays a form with which a logged-in user can edit their Story, as well as a navigation bar with a logout button. If the user changes their mind, they can tap cancel and be redirected to the main page.

* `POST /stories/:id/edit` 
* `POST /users/logout`        log out if logged in 
* `GET /`                     return to home


## `/users/:id`

This page displays an individual user with associated stories and followers, as well as a navigation bar with login/signup or logout buttons. The user can go back to the home page by clicking the logo at the top. The user can view the stories or followers by clicking on them from the list. 

* `GET /users/login`                  log in
* `GET /users/signup`                 sign up
* `POST /users/logout`                log out
* `GET /stories/:id`                 view that exact story
* `GET /`                            return to home
* `GET /users/:id` 
* `GET /users/:id/followers`

APIs 

* `POST /api/users/:id/follow`
* `DELETE /api/users/:id/follow/undo`
