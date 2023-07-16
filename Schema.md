# Postgres Database Schema

## ```users```

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | bigint    | not null, primary key     |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |

* index on ```email, unique: true```
* index on ```session_token, unique: true```

## ```workspaces```

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | bigint    | not null, primary key          |
| ```name```       | string    | not null                       |
| ```owner_id```   | bigint    | not null, indexed, foreign_key |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |

* index on ```owner_id```