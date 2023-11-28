# User Stories 
## Users
### Sign Up
* As an unregistered and unauthroized user, I want to be able to sign up for the website via a sign-up form.
* * When on the /signup page:
* * * I would like to be able to enter my email, and password on a clearly laid out form.
* * * I would like the website to log me in upon successful completion of the sign-up form.
* * * * So that I can seamlessly access the site's functionality
* * When I enter invalid data on the sign-up form:
* * * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* * * So that I can try again without needing to refill forms I entered valid data into.
### Log In 
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
* * When I'm on the /login page:
* * * I would like to be able to enter my email and password on a clearly laid out form.
* * * I would like the website to log me in upon successful completion of the log-in form.
* * * * So that I can seamlessly access the site's functionality
* * When I enter invalid data on the log-up form:
* * * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
* * * * So that I can try again without needing to refill forms I entered valid data into.
### Demo User 
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
* * When I'm on either the /signup or /login pages:
* * * I can click on a Demo User button to log me in and allow me access as a normal user.
* * * * So that I can test the site's features and functionality without needing to stop and enter credentials.
### Log Out 
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
* * While on any page of the site:
* * * I can log out of my account and be redirected to a page displaying recent FauxTweets.
* * * * So that I can easily log out to keep my information secure.
## Photostream
### Create Photostream
* As a logged in user, I want to be able to post new Photostreams.
* * When I'm on the /new-photostream page:
* * * I can write and submit a new photostream.
* * * * So that I can share my photos with my friends.
### Viewing Photostreams
* As a logged in user, I want to be able to view a my photostreams.

* When I'm on the /user_id/photostreams page:
* * I can view all of my photostreams.
* * * So that I can look at and choose to edit any of them that I own.
* As a logged in user, I want to be able to view a specific photo and its associated Comments and Likes.

* When I'm on the /user_id/photo/photo_id page:
* * I can view the Photo, as well as the associated Comments and Likes.
* * * So that I can read and interact with the thoughts of all who viewed my photo, and add my own thoughts in the Comments.
### Updating Photostreams
* As a logged in user, I want to be able to edit my Photostream by clicking an on the photostream.

### Deleting Photostreams
* As a logged in user, I want to be able to delete my Photostream by clicking a on the photostream and navigating to the delete button

## Albums
### Create Albums
* As a logged in user, I want to be able to create new albums
* When I'm on the /user_id/albums page:
* * I should be able to click on the "create album" button.
* * * I can name and add photos on a album.
* * * So that I can share my albums with my friends and fans.
### Viewing Albums
* As a logged in user, I want to be able to view a selection of my albums.
* When I'm on the /user_id/albums page:
* * I can view all of my albums.
### Updating Albums
* As a logged in user, I want to be able to edit my album by clicking on the album itself.
* When I'm on the /user_id/albums/album_id/ page:
* I can click "Edit" to make permanent changes.
* So that I can fix any errors .
### Deleting Albums
* As a logged in user, I want to be able to delete my albums by clickong on the albums itself, and navigating to the delete button .
* * When I'm on the /user_id/albums/album_id/ page:
* * I can click "Delete" to permanently delete my album.