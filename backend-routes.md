# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - return users information
* `GET /api/users/:user_id` - return a particular user
* `POST /api/users` - sign up
### `sessions`
* `POST /api/session` - login
* `DELETE /api/session` - logout
### `servers`
* `GET /api/servers` - returns all the users' servers
* `POST /api/servers` - create a new server
* `PATCH /api/servers/:server_id` - edit an existing server
* `DELETE /api/servers/:server_id` - delete an existing server
### `channels
* `GET /api/channels/:channel_id` - returns a particular channel
* `GET /api/servers/:server_id/channels` - returns all the servers' channels
* `POST /api/servers/:server_id/channels` - creates a new channel within an existing server
* `PATCH /api/channels/:channel_id` - edit an existing channel
* `DELETE /api/channels/:channel_id` - delete an existing channel
### `messages`
* `GET /api/channels/:channel_id/messages` - returns all the channels' messages
* `POST /api/channels/:channel_id/messages` - creates a new message within an existing channel
* `PATCH /api/channels/:channel_id/messages/:message_id` - edit an existing message
* `DELETE /api/channels/:channel_id/messages/:message_id` - delete an existing message
### `direct_messages
* `GET /api/:user_id/direct_messages` - returns a users' direct messages
* `POST /api/:user_id/direct_messages` - creates a new direct message
* `PATCH /api/:user_id/direct_messages/:direct_message_id` - edit an existing direct message
* `DELETE /api/:user_id/direct_messages/:direct_message_id` - delete an existing direct message

** seriously considering making direct messages a subset of channels instead of its own entity