# User-facing routes
## `/`

This is a splash page that displays an attractive photo of a plant, as well as a navigation bar with login/signup, logout, "My Account" buttons. This page also has links to the `/plants` page and `/users` page.

* `GET /`

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`


## `/plants`

This page displays a list of all of the plants in our database, as well as a navigation bar with login/signup, logout, "My Account" buttons. From this page a user can access the individual `/plants/:id` page.

* `GET /plants`

## `/plants/:id`

This page displays an individual plant with associated reviews, likes and tags, as well as a navigation bar with login/signup, logout, "My Account" buttons. If the user is logged in, they can click a dropdown to add the plant to their shelf. Has a button called "Write a review" that links to `/plants/:id/reviews/:id`.

* `GET /plants/:id`
* `POST /plants/:id`

## `/plants/:id/reviews/:id`

This page will allow a logged in user to give the plant a number rating out of five and write a quick message about the plant.

* `GET /plants/:id/reviews/:id`
* `POST /plants/:id/reviews/:id`

## `/users`

This page displays a list of all of the users in our database, as well as a navigation bar with login/signup, logout, "My Account" buttons. From this page a user can navigate to another user's `/users/:id/shelves`

* `GET /users`

## `/users/:id`

This page displays an individual user's account info, as well as a button to update their username and/or profile picture. It also has a button to delete their account. This page is only accessible if you are the owner of that account.

* `GET /users/:id`
* `DELETE /users/:id`
* `PATCH /users/:id`

## `users/:id/shelves`

This page displays a list of the names of a user's shelves. It allows you to create or delete a shelf only if you are the owner of that shelf. It also allows you to navigate to a specific shelf using `users/:id/shelves/:id`

* `GET /users/:id/shelves`
* `POST /users/:id/shelves`
* `DELETE /users/:id/shelves`

## `users/:id/shelves/:id`

This page displays all the plants on this shelf. You can delete a plant from the shelf if you are the owner of the shelf. This page also displays and allows users to add comments on the shelf. If you click on the plant, it will redirect you to that `/plants/:id` page for that plant.

* `GET /users/:id/shelves/:id`
* `POST /users/:id/shelves/:id`
* `DELETE /users/:id/shelves/:id`

## `/tags` (bonus)

This page displays a list of all of the tags in our database, as well as a navigation bar with login/signup, logout, "My Account" buttons. From this page a user can navigate to individual tags called `/tags/:id`.

* `GET /tags`

## `/tags/:id` (bonus)

This page displays all of the plants with the given tag, as well as a navigation bar with login/signup, logout, "My Account" buttons. If the user is logged in, they can click a plant to access the individual `/plants/:id` page.

* `GET /tags/:id`
