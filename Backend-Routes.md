# HTML
* `GET /` => StaticPagesController#root

# API Endpoints
## `users`
* `POST /api/users` => UsersController#create, sign up
* `PATCH /api/users/:id` => UsersController#update, edit
* `POST /api/users` => UsersController#destroy, delete account

## `session`
* `POST /api/session` => SessionsController#create
* `DELETE /api/session` => SessionsController#destroy

## `messages`
* `GET /api/messages/:id` => MessagesController#show
* `POST /api/messages` => MessageController#create
* `PATCH /api/messages/:id` => MessagesController#update

## `channels`
* `GET /api/channels/:id` => ChannelsController#show
* `POST /api/channels` => ChannelsController#create
* `DELETE /api/channels/:id` => ChannelsController#destroy

## `dm_groups`
* `GET /api/dm_groups/:id` => ChannelsController#show
* `POST /api/dm_groups` => ChannelsController#create
