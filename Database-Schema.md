![image of schema](https://github.com/JackRadinger/Discord/blob/main/Wiki_Images/Discord.png)


## `Users`
| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null              |
| email           | varchar   | not null, unique      |
| hashed_password | varchar   | not null              |
| profile_picture | varchar   | allow null            |

* A user hasMany direct_messages
* A user hasMany messages
* A user hasMany joined_servers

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

* A server hasMany channels
* A server hasMany joined_servers
* A server belongs to a user

## `joined_servers` 
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null              |
| server_id   | integer   | not null              |

* a joined_server belongs to a user
* a joined_server belongs to a server

## `channels`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| name         | varchar   | not null              |
| description  | varchar   | allow null            |
| server_id    | integer   | not null              |

* a channel belongs to a server
* a channel hasMany messages

## `messages`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| body         | varchar   | not null              |
| sender_id    | integer   | not null              |
| channel_id   | integer   | not null              |
| updated_at   | datetime  | allow null            |

* a message belongs to a user
* a message belongs to a channel




