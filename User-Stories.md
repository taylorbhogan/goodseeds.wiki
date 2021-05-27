# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
      * I would like to be able to enter my email, name, username, and preferred password on a clearly laid out form.
      * I would like to be able to add an optional profile picture on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered and unauthorized user, I would like an easy to find and obvious Demo User button on the `/signup`, `/login`, and `/` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup`, `/login`, and `/` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a `/` page.
      * So that I can easily log out to keep my information secure.

## Plants
### Create Plants
* As a logged in user, I want to be able to add plants to the database
  * When I'm on the `/plants/new-plant` page:
    * I can add a new plant to the database.
      * So that I or other users can add that plant their shelf.

### Adding Plants
* As a logged in user, I want to be able to add plants from the database to my shelf
  * When I'm on the `/plants/:id` page:
    * I can add a new plant to my shelf

### Viewing Plants
* As a logged out user, I want to be able to view a selection of plants.

* As a logged in user, I want to be able to view a selection of plants.
  * When I'm on the `/plants` page:
    * I can view a list of all the plants in the database

* As a logged in user, I want to be able to view a specific plant and its associated comments and likes.
  * When I'm on the `/plants/:id` page:
    * I can view the content of the plants, as well as the associated comments and likes.
      * So that I can read and interact with the thoughts other users, and add my own thoughts in the comments.

### Updating Plants
* As a logged in user, I want to be able to edit my plant's status by clicking a Status button associated with the plant anywhere that plant appears.
  * When I'm on the `/users/:id/shelves/:id/` page:
    * I can click a dropdown of my shelves and add it to any of those options

### Removing Plants
* As a logged in user, I want to be able to remove my plants by clicking a Remove button associated with the plant on my shelf
  * When I'm on the `/users/:id/shelves/:id/` page:
    * I can click "Remove" to remove a plant I have added to my shelf

## Shelves
* As a logged in user, I want to be able to view my plants
  * When I'm on the `/users/:id/shelves/new-shelf` page:
    * I can create and name a new shelf
      * So that I can categorize my plants
  * When I'm on the `/users/:id/shelves/:id` page:
    * I can view my plants based on the shelf name/category

## Reviews
* As a logged in user, I want to be able to view or add reviews for the associated plant
  * When I'm on the `plants/:id` page:
    * I can view and sort all reviews for the associated plant
    * I can add reviews for the associated plant

## Comments
* As a logged in user, I want to be able to view or add comments for a user's shelf
  * When I'm on the `/users/:id/shelf/` page:
    * I can view comments for the user's shelf
    * I can add comments for the user's shelf

## BONUS - Will flesh out later if we decide to add these
### Tags
### Likes
### Model Sorting