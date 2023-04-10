# Backend Routes

## HTML

- GET to `/` for splash page `#index` at SplashPageController

## API

### `users`

- GET to `api/users` for all users api `#index`
- GET to `api/users/:id` for a specific user info `#show`
- POST to `api/users` for sign up/user creation `#create`
- PATCH to `api/users/:id` for updating a user's info like their username, email, or tag `#update`
- DELETE to `api/users/:id` for deleting a user account `#destroy`

### `session`

- GET to `api/session` to return a CSRF token and get a current user to populate our front-end store `#show`
- POST to `api/session` to sign in `#create`
- DELETE to `api/session` to log out `#destroy`

### `servers`

- GET to `api/servers` to return a collection of servers `#index`
- GET to `api/servers/:id` for a specific server api `#show`
- POST `api/servers` to create a new server `#create`
- PATCH `api/servers/:id` to update a server info `#update`
- DELETE `api/servers/:id` to delete a server `#destroy`

### `private_convos`

- GET to `api/private_convos` to return private convos api `#index`
- GET to `api/private_convos/:id` to return a specific private convo `#show`
- POST to `api/private_convos` to create a new DMs between two users `#create`
- DELETE to `api/private_convos/:id` to delete a private message space `#destroy`

### `messages`

- GET to `api/messages` to get all messages `#index`
- GET to `api/messages/:id` to get a specific message `#show`
- POST to `api/messages` to create a new message `#create` websocket here maybe.. 
- PATCH to `api/messages/:id` to update a message `#update`
- DELETE to `api/messages/:id` to delete a message `#destroy`

### `private_messages`

- GET to `api/private_messages` to get all messages `#index`
- GET to `api/private_messages/:id` to get a specific message `#show`
- POST to `api/private_messages` to create a new message `#create` websocket here maybe.. 
- PATCH to `api/private_messages/:id` to update a message `#update`
- DELETE to `api/private_messages/:id` to delete a message `#destroy`

### `server_subscriptions`

- POST to `api/server_subscriptions` for a user to join a new server `#create`
- DELETE to `api/server_subscriptions/:id` for a user to leave a server `#destroy`

### `invites`

- GET to `api/generate_invite/server/:id` to get a new invite that grants access to a server `api/servers#invite`
- GET to `api/get_invites/server/:id` to get an index of all the invites made `api/servers#invite_index`
- DELETE to `api/destroy_invite/:invite_code` to delete and invalidate a particular invite `api/servers#invite_destroy`
