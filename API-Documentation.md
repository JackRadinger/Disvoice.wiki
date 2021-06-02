# Backend Routes

## `GET /api/user/:id`
* Returns a user's information
## `PUT /api/user/:id`
* Update's a user's profile picture
## `GET /api/user/:id/servers`
* Return a user's joined servers

## `GET /api/auth/`
* Returns a logged in user's information
## `POST /api/auth/signup`
* Signs up a new user
## `POST /api/auth/login`
* Logs in an existing user
## `DELETE /api/auth/`
* Logs out a user

## `POST /api/message/`
* Posts a user's message in a channel
## `PUT /api/message/`
* Edits a user's message in a channel
## `DELETE /api/message/`
* Deletes a user's message in a channel

## `POST /api/direct_message/`
* Posts a user's message in a direct message
## `PUT /api/direct_message/`
* Edits a user's message in a direct message
## `DELETE /api/direct_message/`
* Deletes a user's message in a direct message

## `GET /api/channel/message/`
* Gets all users messages in a channel

## `GET /api/server/`
* Gets server information
## `POST /api/server/`
* Creates a server
## `PUT /api/server/`
* Edits a server
## `DELETE /api/server/`
* Deletes a server


## `POST /api/channel/`
* Creates a channel
## `PUT /api/channel/:id`
* Edits a channel
## `DELETE /api/channel/:id`
* Deletes a channel
