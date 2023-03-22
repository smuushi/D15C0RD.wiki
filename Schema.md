# Database Schema

## ```users```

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
  - notice that multiple users can share the same username or tag number, but only their combination of username and tag must be unique!

## ```