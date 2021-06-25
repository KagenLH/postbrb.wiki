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
  * When I'm on the `/stories/new/` page:
    * I can write and submit a new Story.
      * So that I can share my story with my other postbrb users.
      * If I submit a story without a title I want an error to notify me. If i submit a story with no content, I want an error to notify me.
      * When I submit my story successfully with no errors, I want to be redirected to the page of my new posted story


### Viewing Stories

* As a logged in _or_ logged out user, I want to be able to view the stories for categories I am interested in/search for a category I am interested in and access stories under that category.
    * When I'm on the `/stories` page:
        * I can view the 5 most related stories.
      * So that I can see what new is available to read in the PostBrb community.
      * If I click on a card for one of the stories, I want to be directed to the page for that story so that I can read it.

* As a logged-in/logged-out user/general user, I want to be able to view a specific story and its associated comments and claps.
  * When I'm on the `/stories/:id` page:
    * I can view the content of the story, as well as the associated comments and claps.
      * So that I can read and add comment/clap share my thoughts with the author of the story and postbrb user base.

### Updating Stories

* As a logged-in user, I want to be able to edit my stories by clicking the Edit button associated with the story when on the story page.
  * When I'm on the `/stories/:id`, or `/users/:id/stories` pages:
    * I can click "Edit" to make permanent changes to the story I have posted.
      * So that I can fix any errors I make in my stories.
    * If I don't make any changes to my story in the edit form, the submit button should be greyed out. 
    * If I try to submit the edited story without a title or with empty content, I should receive an error.
    * If I receive an error when I attempt to submit the edit story form, the contents of the form from my previous submission should be refilled into the fields again so that I don't have to type it all again.

### Deleting Stories 

* As a logged-in user, I want to be able to delete my Stories by clicking a Delete button associated with the story anywhere under view story page.
  * When I'm on the `/stories/:id`, or `/users/:id/stories` pages:
    * I can click "Delete" to permanently delete a story I have posted.
      * So that when I would like to delete a story I've written, I can easily remove it.
    * When I click "Delete", I should be presented with a confirmation question confirming that I really want to permanently delete my story.

## Comments

### Create Comment

* As a logged-in user, I want to be able to post comments on other users stories.
* So that I can share my thoughts with the author and other users that read this story
  * I can post comments by clicking on the comment icon. It will not redirect me to another page, instead a side pop up will show up on the right side of the page so that I can also scroll and reread the story while thinking of a comment.
  * When I'm on the `/stories/:id' page:`
    * I can write and submit a comment on the designated add comment form
        * My comment will be written on a text box. I can also bold and or italicize my text.
        * My comment will be posted once I hit the submit button, else I can hit the cancel button if I decided that I don't want to comment anymore.
    * Once I posted my comment it will show up on the comment section. 


### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view all comments on the story I am viewing currently.
  * When I'm on the `/stories/:id` page:
    * I can click on the comment icon and view all comments so that I can read the thoughts that other users have on that story.
      * If I want to see the most relevent comment, there is a dropdown where I can select most relevent. If I want to see the most recent comment, I 
     can select most recent from the drop down. Based on my selection from the drop down, the comments will be reorganize in the order I selected.
    * you can see who posted the comment based on the usernames.    
    * I can also see the comment I wrote if I posted a comment on that story. I can tell if it is my comment by my username and the `you` next to my 
      username to indicate that it is my comment.

### Updating Comment

* As a logged-in user, I want to be able to edit my comment by clicking the `Edit This Response` drop down selection associated with my comment when on the comment section of the `/stories/:id` page.
  * When I'm on the `/stories/:id` page:
    * I select the edit from the drop down selection, the textbox with my comment will show up indicating that I can start editing my comment on that 
     textbox. If I decided not to edit once I click on the edit button, I can just click cancel and no change will be made.
    * Once I finished editing my comment, I can click "Update" to make permanent changes to the comment I have posted.
      * So that I can fix any errors I make in my comments.

### Deleting Comments

* As a logged-in user, I want to be able to delete my Comments by clicking a Delete button associated with the comment somewhere on the story page.
  * When I'm on the `/stories/:id` page:
    * I can click "Delete" to permanently delete a comment I have posted.
      * So that when I would like to delete a comment  I've written, I can easily remove it.
    * Once I click delete, there will be a confirmation of if I want to delete the reponse because once deleted it will be gone forever.
        * On the confirmation popup,  if I decided that I do not want to delete, I can click on the cancel button. Then, it will redirect me back to 
           the comment section where I can still see my comment.
        * On the confirmation popup, If I decided that yes I want to actually delete my comment, I will click on the `delete response` button which 
            will delete my comment permanently and then redirect me back to the comment section. 

## Applauds

### Add appluad 

* As a logged-in user, I want to be able to clap on other users' stories or comments on that story.
  * When I'm on the `/stories/:id' page:
    * I can click a clap icon to add a clap on a specific story or comment. The applaud icon is then highlighted. 
    * as a user I can 
      * So that I can express my enthusiasm for the story or comment with the author and other users that read this story 

### View applauds

* As a logged in _or_ logged out user, I want to be able to have claps displayed automatically for a story or comment. This clap will be visually near the stories or comment  
  * When I'm on the `/stories/:id` page:
    * I can view them all automatically and see all claps attached to that story or comment.
    * So that I can see the enthusiasm of the community for that story or comment.
    * I also have the option to click on the number of claps to view all the followers who have clapped on this story

### Delete appluads / Undo Appluad 

* As a logged-in user, I want to be able to delete/undo applaud my applaud by clicking on the highlighted aplaud icon button associated with the comment or story somewhere on the story page.
    * When I'm on the `/stories/:id` page:
    * I can click the three dots on the right top corner in the navbar of the story and choose to undo the applaud option from the drop-down 
      menu icon to permanently remove my clap.
    * So that when I change my mind about the story or comment I can easily remove it 

## Followers 

### follow 
* As a logged in user I want to be able to follow other users
    *When I’m on the `/user/:id` page
       *The follow button is automatically visible next to the author's name when the `/user/:id` page is loaded. Once the button clicked, the 
        follow becomes  following, confirming that I am now following that user
       *I’d like to follow so that I can show my support to the author as well as support for the content this user/author is creating. 
         Depending on who I follow, my recommended for me categories is influenced by the type of content say the author is producing  

### un-follow 

* As a logged in user I want to be able to unfollow a user I decide to no longer support 
      * When I’m on the `/user/:id`
      *The following is automatically visible next to the author’s name whom I had followed previously. Once I click the following button, it 
       is reverted back to the follow option giving me the option  to follow again at a later time 
      *This gives me the option to choose who I want to continue to follow or not. Altering my recommended categories

### view followers 

* As a logged-in user or demo user, I want to be able to see the number of followers another user/author has. 
    * When I’m on the `users/:id` page or the `users/about/:id`
        *The amount of followers is displayed next to the follow or following button. When clicked I am 
          directed to a new page  `user/:id/following` where I can view all the followers for this user/author 
     
         * This gives me a way to judge how popular an author is and thus potentially prompting me to explore 
           the author's content. 	

### block-user // optional 

*As a logged-in user, I want the option to block users if I feel the need to. 
    *When I’m on the `/users/:id` 
    *The block user button is accessible when accessing the author page 
    *This  gives me the opportunity to create a safe space

## view following // optional 

* As a logged in user or demo user, I want to be able to see the number of users the author in question is following 
When I’m on the users/:id/about/` The number of users the author is following is displayed next to the number of followers the users have 
This allows me to explore what user this author is inspired by
