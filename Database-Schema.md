![image of schema](https://github.com/JackRadinger/Discord/blob/main/Wiki_Images/DiscordDBSchema.pdf)


## `Users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null              |
| email           | varchar   | not null, unique      |
| hashed_password | varchar   | not null              |
| profile_picture | varchar   | allow null            |

## `direct_messages`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| id               | integer   | not null, primary key |
| body             | varchar   | not null              |
| sender_id        | integer   | not null              |
| recipient_id     | integer   | not null              |
| created_at       | datetime  | not null              |

## `servers`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| owner_id      | integer   | not null              |
| name          | varchar   | not null              |
| server_picture| varchar   | allow null            |
| invite        | varchar   | not null              |

## `joined_servers` 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| server_id   | integer   | not null              |


## `channels`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| description  | varchar   | allow null            |
| server_id    | integer   | not null              |

## `messages`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| body         | varchar   | not null              |
| sender_id    | integer   | not null              |
| channel_id   | integer   | not null              |
| updated_at   | datetime  | allow null            |
