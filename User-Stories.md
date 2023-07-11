# Users
## Sign Up
* As an non-logged-in user, I want to be able to sign up through a sign-up page
  * On `/sign-up` I would like to enter my email, username, first name, last name, and password into a form
  * Once successfully submitted, I want to be logged in and sent to `/`, which is different for logged in users
  * If a submission is unsuccessful, I would like to be informed of the validations I did not pass and I would like my valid entries to still be there, aside from my password

## Log in
* As a non-logged-in user, I want to be able to log in through a log in page
  * On `/log-in` I would like to enter my email or username and password
  * Once successfully submitted, I want to be logged in and sent to `/` which is different for logged in users
  * If a submission is unsuccessful, I would like to be informed of the validations I did not pass and I would like my username or email to still be there

## Demo User
* As a non-logged-in user, if I don't have an account and don't want to make one, I would like to be able to use a demo login to see features
* There should be a demo login button on both the `/sign-up` and `/log-in` pages
  * If I click this button, I will be logged in as a demo user and I will be able to access all of the site's features

## Log Out
* As a logged-in user, I want to be able to log out by clicking on my profile icon in the top right of any page, then pressing the sign out button
  * Upon logging out, I want to be redirected back to `/`, which will be different now that I am not logged in

# Photos
## Post Photos
* As a logged-in user, I want to be able to post a new photo by pressing the upload button at the top right of any page
* When I'm on the `photos/upload` page,
  * I want to give my photo a title
  * I want to upload an image and then optionally add a description to it
## View Photos
* I want to be able to view all photos on `/explore`
  * On this page, I want to be able to hover over a photo and see its title, photographer, number of favorites, number of comments, and be given the option to add it to an album
* I want to be able to click on a specific photo and be taken to its individual photo page: `/photos/:photoId`
  * There, I want to see the previously mentioned information, as well as the description, comments, and albums the photo is in
* I want to be able to view all the photos uploaded by a user on the `/photos/:userId/` page
## Update Photos
* As a logged-in user, I want to be able to edit photos I uploaded by clicking an Edit button associated with the photo on the `/photos/:userId` page that corresponds to my user ID
## Delete Photos
* As a logged-in user, I want to be able to delete photos I uploaded by clicking a Delete button associated with the photo the `/photos/:userId` that corresponds to my user ID

# Comments
## Create Comment
* As a logged-in user, I want to be able to comment on a photo (including my own) on a `/photos/:photoId` page
## View Comments
* I want to be able to see all of the comments for a photo when I'm on a `/photos/:photoId` page
## Update Comment
* As a logged-in user, I want to be able to edit a comment on a `/photos/:photoId` page for comments that I wrote
## Delete Comment
* As a logged-in user, I want to be able to delete a comment on a `/photos/:photoId` page for comments that I wrote

# Albums
## Create Album
* As a logged-in user, I want to be able to create an album on my `/photos/:userId/albums` page
## View Albums
* I want to be able to see a user's albums on their `/photos/:userId/albums` page
* I want to be able to view all of the photos in an album at on its `/photos/:userId/albums/:albumsId` page
## Delete Album
* As a logged-in user, I want to be able to delete an album on my `/photos/:userId/albums` page

# Favorites
## Favorite a Photo
* As a logged-in user, I want to be able to favorite a photo on a `/photos/:photoId` page
## View Favorites
* I want to be able to see all of the photo a user favorited on that user's `/photos/:userId/favorites` page (including my own)
## Remove Favorite
* As a logged-in user, I want to be able to remove a favorite from a photo on the `/photos/:photoId` and my `/photos/:userId/favorites` pages


