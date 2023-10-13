# User Stories
## Users
### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /signup page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the /login page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.
### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on the /login page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the /login page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent Posts.
      * So that I can easily log out to keep my information secure.
## 1. Posts
### Create Posts
* As a logged in user, I want to be able to create new posts.
  * When I'm on the /new-post page:
    * I can upload and submit multiple new images for a post.
      * So that I can share my new artwork with friends.
### Viewing Posts
* As a logged in or logged out user, I want to be able to view a selection of the most recent Posts.
  * When I'm on the /posts page:
    * I can view the most recently created Posts.
      * So that I can see and interact with the artwork of my friends.
* As a logged in or logged out user, I want to be able to view a specific post and its associated Reactions.
  * When I'm on the /posts/:id page:
    * I can view the content of the Post, as well as the associated Reactions.
      * So that I can see and interact with the artwork of my friends and add my own Reactions.
### Updating Posts
* As a logged in user, I want to be able to edit my Posts by clicking an Edit button associated with the Post.
  * When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
    * I can click "Edit" to make permanent changes to Posts I have created.
      * So that I can fix any errors I make in my posts.
### Deleting Posts
* As a logged in user, I want to be able to delete my Posts by clicking a Delete Button associated with the Post.
  * When I'm on the /posts, /posts/:id, or /users/:id/posts pages:
    * I can click "Delete" to permanently delete a Post I have created.
      * So that I can remove any evidence of my old, terrible art.
## 2. Reactions
### Create Reactions
* As a logged in user, I want to be able to post new Reactions.
  * When I'm on the /posts page:
    * I should be able to click on the "React" button.
    * I can add emojis and submit a new Reaction on a Post.
      * So that I can share my reactions with my friends about that Post.
### Viewing Reactions
* As a logged in or logged out user, I want to be able to view a selection of recent Reactions on a Post.
  * When I'm on the /posts page:
    * I should be able to click on the "React" button.
    * I can view some of the most recent Reactions.
      * So that I can see the reactions of others to the artwork.
### Updating Reactions
* As a logged in user, I want to be able to edit my Reactions by clicking on an "Edit" button associated with the Reaction.
  * When I'm on the /posts/:id, or /users/:id/posts pages:
    * I can click "Edit" to make permanent changes to Reactions that I have posted.
      * So that I can fix any errors I make in my Reactions.
### Deleting Reactions
* As a logged in user, I want to be able to delete my Reactions by clicking a "Delete" button associated with the Reaction.
  * When I'm on the /posts/:id or /users/:id/posts pages:
    * I can click "Delete" to permanently delete a Reaction I have posted/
      * So that when I realize that my emojis make no sense I can remove any evidence of my buffoonery.
## 3. Likes
### Add a like
* As a logged in user, I want to be able to add a like to a post by clicking a "Like" button associated with the post.
  * When I am viewing a post:
    * I can click "Like" to add the post to my "liked posts"
      * So that I can easily come back to view my favorite posts.
### Viewing Likes
* As a logged in user, I want to be able to view my liked posts by clicking an easy to find "Likes" button on the navigation bar.
  * When I am on any page of the site:
    * I can click a "Likes" button on the navigation bar to be directed to a page that displays my liked posts.
      * So that I can easily see all of my liked posts.
### Removing a like
* As a logged in user, I want to be able to remove a like from a post by clicking the same "Like" button associated with a post.
  * When I am viewing a post:
    * I can click the "Like" button of a post I have previously liked to remove my Like:
      * So that if I accidentally like something or my tastes change I can easily change the posts I've liked.