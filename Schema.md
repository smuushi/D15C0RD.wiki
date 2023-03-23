# Database Schema

## `users`

| column name             | data type | details | 
| -----------             | ----------| ---- |
| ```id```                | intege    | not null, primary key |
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
- `servers` `has_many` `subscriptions` as a subscribed-to server. 

#### Indirect Associations

- `servers` `has_many` `subscribers` `through` their `subscriptions`

## ``` messages ``` 

| column name             | data type | details | 
| -----------             | ----------| ----    |
| ``` id ``` | integer| not null, primary key|
| ``` author_id ``` | integer | not null, indexed |
| ``` content ``` | string | not null |
| ``` context_id ``` | integer | not null |
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

- NOTE that `context_id` refers to where the author made the message. 

# Some Join Tables

## ``` server_subscriptions ```
| column name             | data type | details | 
| -----------             | ----------| ----    |
| ``` id ``` | integer| not null, primary key|
| ``` subscriber_id ``` | integer | not null |
| ``` server_id ``` | integer| not null|
| ``` created_at ```      | datetime  | not null |
| ``` updated_at ```      | datetime  | not null |

