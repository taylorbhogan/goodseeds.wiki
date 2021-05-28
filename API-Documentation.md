# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments

* A logged in user may create or delete one of their own comments, adding or removing it from the list of visible comments without causing a refresh/redirect.

  * `DELETE /api/comments/:id`
  * `PUT /api/comments/:id`
  * `POST /api/comments/:id`

## Likes

* A logged in user can like or unlike a comment with visible confirmation without causing a refresh/redirect.

  * `POST /api/comments/:id/likes`
  * `DELETE /api/comments/:id/likes`

## Reviews

* A logged in user may delete one of their own reviews, removing it from the list of visible reviews without causing a refresh/redirect.

  * `DELETE /api/reviews/:id`

## Plants on Shelves

* A logged in user may remove a plant from their shelf on that shelf's page (`/users/:id/shelves/:id`) without causing a refresh/redirect. They may add a plant to their shelf on the plant's page (`/plants/:id`) without causing a refresh/redirect.

  * `DELETE /api/plants-to-shelves/:id`
  * `POST /api/plants-to-shelves/:id`
