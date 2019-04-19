#### /Start [lobby id]
Sends a call to all clients connected to the lobby to start. Start command will be formatted as follows {0|S}. The zero means that it is comming from the server, and S means start. If the lobby id parameter in the command is 0 then all lobbies on the server will be targeted.
***
#### /Lobby create
Creates a separate lobby on the server with a unique id which will be displayed in the server console.
***
#### /Lobby drop [client id]
The selected client will be dropped from the lobby and deleted.
***
#### /Lobby join [lobby id] [client id]
This command moves a client from one lobby to another. The server will search for the client and when found it will move this client from the old lobby to the new selected one. Please note that it is the new lobby id which is the lobby parameter in the command. The old lobby will be found by the server if it exists.
***
#### /Stop
Terminates the server by dropping all lobbies and all clients connected to them,