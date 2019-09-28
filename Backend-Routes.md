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


## `workspaces`
* `GET /api/workspaces/:id` => WorkspacesController#show (fetch data associated with the workspace)
* `POST /api/workspaces` => WorkspacesController#create

## `channels`
* `GET /api/workspaces/:workspace_id/channels/:id` => ChannelsController#show
* `POST /api/workspaces/:workspace_id/channels` => ChannelsController#create
* `DELETE /api/channels/:id` => ChannelsController#destroy

## `dm_groups`
* `GET /api/workspaces/:workspace_id/dm_groups/:id` => ChannelsController#show
* `POST /api/workspaces/:workspace_id/dm_groups` => ChannelsController#create
