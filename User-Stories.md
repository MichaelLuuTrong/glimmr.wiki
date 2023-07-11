# Users
## Sign Up
* As an non-logged-in user, I want to be able to sign up through a sign-up page
  * On `/register` I would like to enter my email, username, and password into a form
  * Once successfully submitted, I want to be logged in and sent back to the page that sent me to the sign-up page
  * If a submission is unsuccessful, I would like to be informed of the validations I did not pass and I would like my valid entries to still be there, aside from my password

## Log in
* As a non-logged in user, I want to be able to log in through a log-in page
  * On `/login` I would like to enter my email or username and password
  * Once successfully submitted, I want to be logged in and sent back to the page that sent me to the log-in page
  * If a submission is unsuccessful, I would like to be informed of the validations I did not pass and I would like my username to still be there

## Demo User
* As a non-logged-in user, if I don't have an account and don't want to make one, I would like to be able to use a demo login to see features
* There should be a demo login button on both the `/register` and `/login` pages
  * If I click this button, I will be logged in as a demo user and I will be able to access all of the site's features

## Log Out
* As a logged-in user, I want to be able to log out by clicking on my profile icon in the top right of any page, then pressing the sign out button
  * Upon logging out, I want to be redirected back to `/`

# Posts
## Create Post
* As a logged-in user, I want to be able to make a new post by pressing the upload button near the top left of any
* When I'm on the `/upload` page,
  * I want to give my post a title
  * I want to be able to add an image and then optionally add a description to it
## View Posts
* I want to be able to view all posts on `/`
  * On `/`, I also want to see the rating of the post and the number of comments
* I want to be able to click on a specific post and see more information about it such as:
  * The comments themselves
  * All of the images, if there are multiple in a post
  * Descriptions/captions 
* I want to be able to view all the posts by a user on the `/users/:id/posts` page
## Update Posts
* As a logged-in user, I want to be able to edit the posts I wrote by clicking an Edit button associated with the post on the `/users/:id/posts` that corresponds to my user ID.
* As a logged-in user, I want to be able to edit the posts I wrote by clicking an Edit button on the the `/posts/:id` page
## Delete Posts
* As a logged-in user, I want to be able to delete the posts I wrote by clicking a Delete button associated with the post the `/users/:id/posts` that corresponds to my user ID.
* As a logged-in user, I want to be able to delete the posts I wrote by clicking an Edit button on the `/posts/:id` page

# Comments
## Create Comment
* As a logged-in user, I want to be able to comment on a post (including posts by me) by clicking on either the comment button on the main page, or on the comment button on the the `/posts/:id` page
## View Comments
* I want to be able to see all of the comments for a post when I'm on the `/posts/:id` page
## Update Comment
* As a logged-in user, I want to be able to edit a comment on the `/posts/:id` page for comments that I wrote
## Delete Comment
* As a logged-in user, I want to be able to delete a comment on the `/posts/:id` page for comments that I wrote
# Favorites
## Favorite a Post
* As a logged-in user, I want to be able to favorite a post on both the `/` and `/posts/:id` pages
## View Favorites
* As a logged-in user, I want to be able to see all of the posts that I favorited on the `/user/:id/favorites` page
## Remove Favorite
* As a logged-in user, I want to be able to remove a favorite from a post on the `/`, `/posts/:id`, and `/user/:id/favorites` pages

# Likes
## Like a Post
* As a logged-in user, I want to be able to like a post on both the `/` and `/posts/:id` pages
## View Rating of Post
* I want to be able to see the rating of a post on both the `/` and `/posts/:id` pages
## Remove a Like from a Post
* As a logged-in user, I want to be able to remove a like from a post I liked on both the `/` and the `/posts/:id` pages
