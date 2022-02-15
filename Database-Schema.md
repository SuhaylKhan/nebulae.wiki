![Database Schema](https://github.com/SuhaylKhan/nebulae/blob/main/wiki-images/nebulae-db-schema.png)

# users

| Column Name     | Datatype     | Constraints      |
|-----------------|--------------|------------------|
| id              | INTEGER      | PK, NOT NULL     |
| first_name      | VARCHAR(50)  | NOT NULL         |
| last_name       | VARCHAR(50)  | NOT NULL         |
| username        | VARCHAR(25)  | NOT NULL, UNIQUE |
| email           | VARCHAR(255) | NOT NULL, UNIQUE |
| hashed_password | VARCHAR(255) | NOT NULL         |
| created_at      | TIMESTAMP    | NOT NULL         |
| updated_at      | TIMESTAMP    | NOT NULL         |

# servers

## users_servers (association table)

# channels

# channel_messages

# direct_channels

## users_direct_channels (association table)

# direct_messages