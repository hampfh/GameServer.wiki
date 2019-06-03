The server commands are instructions which can be entered from the server console in order to manage the server. The server command can manage operations for individual clients, lobbies and also the whole server.

# Client commands

### /Client [client id] drop  
**Description:**  
When called the server will search for the entered client and if found detach and drop it.  
**Params:**   
_client id_: The id of the client to drop.

# Lobby commands
### /Lobby create [name tag]
**Description:**  
Creates a separate lobby on the server with a unique id which will be displayed in the server console.  
**Params:**  
_name tag_: (optional) Possibility to give your lobby a specific name. 
***
### /Lobby list
**Description:**  
This command prints out a table with all running clients in the server console. The command offers information about the lobby id and the number of clients connected to each lobby.
***
### /Lobby [lobby id] list
**Description:**  
The lobby list command works a little bit like the overall lobby list command with but is a bit more specific. The lobby list will show the number of connected clients to the targeted lobby and show all the clients with their id.  
**Params:**  
_lobby id_: The id of the lobby (or its name tag) to start. 
***
### /Lobby [lobby id] start  
**Description:**  
Sends a call to all clients connected to the lobby to start. The connected clients will receive a command formatted as follows `{0|S}`. The zero means that it is coming from the server, and S means "start".  
**Params:**  
_lobby id_: The id of the lobby (or its name tag) to start. If lobby id is 0 then all lobbies will be targeted. 
### /Lobby [lobby id] pause  
**Description:**  
Sends a call to all clients connected to the lobby to pause. The connected clients will receive a command formatted as follows `{0|P}`. The zero means that it is coming from the server, and P means "pause".  
**Params:**  
_lobby id_: The id of the lobby (or its name tag) to pause. If lobby id is 0 then all lobbies will be targeted. 
***
### /Lobby [lobby id] drop  
**Description:**  
The selected lobby will be dropped from the server. All clients attached to this lobby will also be dropped.  
**Params:**   
_lobby id_: The id of the lobby (or its name tag) to drop. If lobby id is 0 then all lobbies will be targeted. 
***
### /Lobby [lobby id] summon [client id]
**Description:**  
This command moves a client from whatever lobby it is in to a new selected one.  
**Params:**   
_lobby id_: The id of the lobby (or its name tag) to move the client to.  
**Note:** The lobby where the client is currently attached before call will be found automatically by the server if it exists.
_client id_: The id of the client to perform move action on.

# Server commands
### /Stop
**Description:**  
Terminates the server by dropping all lobbies and all clients connected to them.