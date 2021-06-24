# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the login form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged-in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to the homepage for unregistered users.
      * So that I can easily log out to keep my information secure.

## Stories

### Create Story

* As a logged-in user, I want to be able to post new stories making me an author.
  * When I'm on the `/new story page:
    * I can write and submit a new Story.
      * So that I can share my story with my other postbrb users.
        * if I submit a story without a title I want an error to notify my. If i submit a story with no content, I want and error to notify me


### Viewing Stories

* As a logged in _or_ logged out user, I want to be able to view the stories for categories I am interested in/search for a category I am interested in and access stories under that category.
  * When I'm on the `/stories` page:
    * I can view the 5 most related stories.
      * So that I can read and share my thoughts with the author/user-base of the story.

* As a logged-in/logged-out user/general user, I want to be able to view a specific story and its associated comments and claps.
  * When I'm on the `/stories/:id` page:
    * I can view the content of the story, as well as the associated comments and claps.
      * So that I can read and add comment/clap share my thoughts with the author of the story and postbrb user base.

### Updating Stories

* As a logged-in user, I want to be able to edit my stories by clicking the Edit button associated with the story when on the story page.
  * When I'm on the `/stories/:id`, or `/users/:id/stories` pages:
    * I can click "Edit" to make permanent changes to the story I have posted.
      * So that I can fix any errors I make in my stories.

### Deleting Stories 

* As a logged-in user, I want to be able to delete my Stories by clicking a Delete button associated with the story anywhere under view story page.
  * When I'm on the `/stories/:id`, or `/users/:id/stories` pages:
    * I can click "Delete" to permanently delete a story I have posted.
      * So that when I would like to delete a story I've written, I can easily remove it.

## Comments

### Create Comment 

* As a logged-in user, I want to be able to post comments on other users stories.
  * When I'm on the `/stories/:id' page:
    * I can write and submit a commit on the designated add comment form under the story.
      * So that I can share my thoughts with the author and other users that read this story 

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view all comments on the story I am viewing currently.
  * When I'm on the `/stories/:id` page:
    * I can view the all attached to that story.
      * So that I can read the thoughts that other users have on that story.

### Updating Comment

* As a logged-in user, I want to be able to edit my comment by clicking the Edit button associated with the comment when on the `/stories/:id` page.
  * When I'm on the `/stories/:id` page:
    * I can click "Edit" to make permanent changes to the comment I have posted.
      * So that I can fix any errors I make in my comments.

### Deleting Comments 

* As a logged-in user, I want to be able to delete my Comments by clicking a Delete button associated with the comment somewhere on the story page.
  * When I'm on the `/stories/:id` page:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I would like to delete a comment  I've written, I can easily remove it.

## Claps

### Add Clap 

* As a logged-in user, I want to be able to clap on other users stories or comments on that story.
  * When I'm on the `/stories/:id' page:
    * I can click a clap icon to add a clap on a specific story or comment
      * So that I can express my enthusiasm for the story or comment with the author and other users that read this story 

### View Claps

* As a logged in _or_ logged out user, I want to be able to have claps displayed automatically for a story or comment. This clap will be visiually near the stories or comment  
  * When I'm on the `/stories/:id` page:
    * I can view the all automatically see all claps attached to that story or comment.
      * So that I can see the enthusian of the community for that story or comment.

### Delete Claps 

* As a logged-in user, I want to be able to delete my clap by clicking on the highlighted clap icon button associated with the comment or story somewhere on the story page.
  * When I'm on the `/stories/:id` page:
    * I can click the highlighted clap icon to permanently remove my clap.
      * So that when I change my mind about the story or comment I can easily remove it 

## Followers 

### 

