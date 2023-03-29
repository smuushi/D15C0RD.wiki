# Backend Routes

### `users`

- GET to `api/users` for all users api `#index`
- GET to `api/user/:id` for a specific user info `#show`
- POST to `api/users` for sign up/user creation `#create`
- PATCH to `api/users/:id` for updating a user's info like their username, email, or tag `#update`
- DELETE to `api/users/:id` for deleting a user account `#destroy`

### `session`

- GET to `api/session` to return a CSRF token and get a current user to populate our front-end store `#show`
- POST to `api/session` to sign in `#create`
- DELETE to `api/session` to log out `#destroy`

### `servers

- GET to `api/servers` to return a collection of servers `#index`
- GET to `api/servers/:id` for a specific server api `#show`
- POST `api/servers` to create a new server `#create`
- PATCH `api/servers/:id` to update a server info `#update`
- DELETE `api/servers/:id` to delete a server `#destroy`

###