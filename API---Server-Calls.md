## Server Call - Id 0
Okay, so we already know that the first digit which is received from the server is the id of the client. This id goes from 1 and up. However, `0` means that the command is sent from the server directly. 

`{0|command}` is, therefore, a command sent to the client directly from the server. An example of when this is used would be when starting a game. The server sends out a start message which let all clients know that the game is about to start. In that case, the client would receive `{0|S}`, `0` means Server and `S` for start.