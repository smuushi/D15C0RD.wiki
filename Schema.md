# Database Schema

## `users`

| column name             | data type | details | 
| -----------             | ----------| ---- |
| ```id```                | integer   | not null, primary key |
| ``` email ```           | string    | not null, indexed, unique|
| ``` password_digest ``` | string    | not null|
| ``` session_token ```   | string    | not null, indexed, unique |
| ``` username ```        | string    | not null, indexed |
| ``` tag ```             | integer   | not null, indexed |
| ``` avatar ```.         | string    | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

- index on ```email, unique: true```
- index on ```session_token, unique: true```
- index on ```[username, tag], unique: true```
  - NOTE that multiple users can share the same username or tag number, but only their combination of username and tag must be unique!

#### Direct Associations 
- `users` `has_many` `servers` as an owner.
- `users` `has_many` `messages` as an author. 
- `users` `has_many` `server_subscriptions` as a subscriber.

#### Indirect Associations
- `users` `has_many` subscribed-to servers `through` their `server_subscriptions`


## ``` servers ``` 
| column name             | data type | details | 
| -----------             | ----------| ----    |
| ```id``` | integer | not null, primary key|
| ```name``` | string | not null | 
| ```owner_id``` | integer | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |
- index on `owner_id`
- `owner_id` references `users`

#### Direct Associations

- `servers` `belongs_to` `users` as an owned server. 
- `servers` `has_many` `channels` as owned channels. 
- `servers` `has_many` `subscriptions` as a subscribed-to server. 

#### Indirect Associations

- `servers` `has_many` `subscribers` `through` their `subscriptions`
- `servers` `has_many` `messages` `through` their `channels`

## `channels`

| column name             | data type | details | 
| -----------             | ----------| ----    |
| ```id``` | integer | not null, primary key|
| ```name``` | string | not null | 
| ```server_id``` | integer | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |
- index on `server_id`
- `server_id` references `servers`

#### Direct Associations

- `channels` `belongs_to` `servers` as a channel. 
- `channels` `has_many` `messages` as the place where messages are posted.


## `private_convos`

| column name             | data type | details | 
| -----------             | ----------| ----    |
| ```id``` | integer | not null, primary key|
| ```first_user_id``` | integer | not null, indexed| 
| ```second_user_id``` | integer | not null, indexed |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

- index on `first_user_id`
- `first_user_id` references `users`

- index on `second_user_id`
- `second_user_id` references `users`

- index on ```[first_user_id, second_user_id], unique: true```






## ``` messages ``` 

| column name             | data type | details | 
| -----------             | ----------| ----    |
| ``` id ```              | integer| not null, primary key|
| ``` author_id ```       | integer | not null, indexed |
| ``` content ```         | string | not null |
| ``` context_id ```      | integer | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

- NOTE that `context_id` refers to where the author made the message. 
- Index on `context_id`
- `context_id` refers to `channels`
- Index on `author_id`
- `author_id` refers to `users`


#### Direct Associations

- `messages` `belongs_to` `users` as an authored message. 
- `messages` `belongs_to` `channels` as the message's context. 


## ``` private_messages ``` 

| column name             | data type | details | 
| -----------             | ----------| ----    |
| ``` id ```              | integer| not null, primary key|
| ``` author_id ```       | integer | not null, indexed |
| ``` content ```         | string | not null |
| ``` convo_id ```      | integer | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

- NOTE that `convo_id` refers to where the author made the message. 
- Index on `convo_id`
- `context_id` refers to `convos`
- Index on `author_id`
- `author_id` refers to `users`


#### Direct Associations

- `messages` `belongs_to` `users` as an authored message. 
- `messages` `belongs_to` `servers` as the message's context. 


# Some Join Tables

## ``` server_subscriptions ```
| column name             | data type | details              | 
| -----------             | ----------| ----                 |
| ``` id ```              | integer   | not null, primary key|
| ``` subscriber_id ```   | integer   | not null, indexed    |
| ``` server_id ```       | integer   | not null, indexed    |
| ``` created_at ```      | datetime  | not null             |
| ``` updated_at ```      | datetime  | not null             |

- Index on `subscriber_id`
- `subscriber_id` refers to `users`
- Index on `server_id`
- `server_id` refers to `servers`

#### Direct Associations

- `server_subscriptions` `belongs_to` `users`
- `server_subscriptions` `belongs_to` `servers`

