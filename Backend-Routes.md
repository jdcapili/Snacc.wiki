# HTML
* `GET /` => StaticPagesController#root

# API Endpoints
## `users`
* `POST /api/users` => UsersController#create, sign up
* `PATCH /api/users/:id` => UsersController#update, edit
* `POST /api/users` => UsersController#destroy, delete account

## `session`
* `POST`
* `DELETE`

## `messages`
* `GET`
* `POST`
* `PATCH`
* `DELETE`

## `workspaces`
* `GET` (fetch data associated with the workspace)
* `POST`

## `channels`
* `GET`
* `POST`
* `DELETE`

## `dm_groups`
* `GET`
* `POST`
