## User Routes

* GET `/users/:userId` *Get a specific user by their id*

* POST `/users` *Create a new user*

* PUT `/users/:userId` *Update an existing user's attributes*

* DELETE `/users/:userId` *Delete an existing user*

* GET `/users/servers/:serverId` *Get all users that belong to a specific server*

* GET `/users/channels/:channelId` *Get all users that belong to a specific channel*

## Server Routes

* GET `/servers/:serverId` *Get a server by its id*

* GET `/servers` *Get all servers*

* POST `/servers` *Create a new server*

* PUT `/servers/:serverId` *Update a server's attributes*

* DELETE `/servers/:serverId` *Delete a specific server by id*

* GET `/servers/users/:userId` *Get all servers owned by a specific user by their id*

## Channel Routes

* GET `/channels/:channelId` *Get a specific channel by its id*

* POST `/channels` *Create a new Channel*

* PUT `/channels/:channelId` *Update an existing channel's attributes*

* DELETE `/channels/:channelId` *Delete an existing channel*

* GET `/channels/users/:userId` *Get all channels that belong to a specific user*

* GET `/channels/servers/:serverId` *Get all channels that belong to a specific server*

## Messages Routes

* GET `/messages/channels/:channelId` *Get all messages that belong to a channel*

* POST `/messages` *Create a new message*

* PUT `/messages/:messageId` *Update an existing message*

* DELETE `/messages/messageId` *Delete an existing message*





