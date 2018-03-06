**disMike Routes**

***

**Frontend Routes**
* /login
* /signup
* /user/:userID/server/:serverID - Server view with all channels in the server
* /user/:userID/server/:serverID/channel/:channelID - all messages in that channel
* /user/:userID/server/:serverID/dm -- list of all direct message channels
* /user/:userID/server/:serverID/dm/:dm_id  -- all messages for specific direct message channel

***

**API Endpoints**

Users

* GET /api/users - returns the user information for the User Search feature
* POST /api/users - sign up
* PATCH /api/users/:user_id - update user
* DELETE /api/users/:user_id - delete user

Session

* POST /api/sessions - user logs in
* DELETE /api/sessions - logs out current user

Server

* POST /api/server - create channel
* GET /api/server/:server_id - returns channel
* PATCH /api/server/:server_id - update channel
* DELETE /api/server/:server_id - delete channel

Channel

* POST /api/channel - create channel
* GET /api/channel - returns all channel for server
* GET /api/channel/:channel_id - returns channel
* PATCH /api/channel/:channel_id - update channel
* DELETE /api/channel/:channel_id - delete channel

Message

* POST /api/messages/ - create message
* GET /api/messages/ - returns all messages for channel/direct messages

DirectMessages

* POST /api/directmessages/ - create direct message channels
* GET /api/directmessages/ - returns all direct messages associated with user

