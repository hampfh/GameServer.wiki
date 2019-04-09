For the server to be able to communicate with the clients, rather than only having the clients talk to each other there needs to be some form of API. Here are all calls associated with server communication rather than direct passthrough to other clients.

## Server Call - Id 0
Okay so we already know that the first digit which is received from the server is the id of the client. This id goes from 1 and up. However, `0` means that the command is sent from the server directly. 

`{0|command}` is, therefore, a command sent to the client directly from the server. An example of when this is used would be when starting a game. The server sends out a start message which let all clients know that the game is about to start. In that case, the client would receive `{0|S}`, `0` means Server and `S` for start.

***
## Client connecting
There is actually no real command for this. It's up to the clients itself to determine if a client is new or not. When receiving data the client will have to check if the id is recognized from earlier. Since the server relies on the clients sending something every iteration the clients will directly see if a new connection appears.  

## Client disconnecting
When a clinet has disconnected the server will send a message to all remaining clients telling them that Client#X has disconnected. A disconnect command looks like `{client_id|D}`, D for dead or disconnected.
