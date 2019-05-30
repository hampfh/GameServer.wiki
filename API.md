There are two types of calls, calls that the client send to the server so called `Send` operation and the calls that the client receive from the server called `Receive` operations. It will be documented underneath each API call what of these two types the call is. The server API uses id 0 for receive calls. This means that if the client receives a command from id 0 it is an API issued by the server. However, if the client want to perform a send call it must start it's command with the `#` character. This will tell the server to interpret the command not as a package to forward but instead as an API call.

## API calls:
#### [~~Create lobby~~]() - [Send]
_Creating a server lobby_  
***
#### [Detect pause](../wiki/API-:-Detect-a-game-pause) - [Receive]
_Receive command from server to pause the currently running gameloop_
***
#### [Detect start](../wiki/API-:-Detect-a-game-start) - [Receive]
_Receive command from server to engage gameloop_
***
#### [Disconnect](../wiki/API-:-Detect-client-disconnect) - [Receive]
_Manage a disconnection from other client_
***
#### [Join lobby](../wiki/API-:-Join-a-lobby) - [Send]
_Join a server lobby_  
***
#### [Leave lobby](../wiki/API-:-Leave-a-lobby) - [Send]
_Leave a lobby and connect to main_
***
#### [New connection](../wiki/API-:-Detecting-new-client-connection) - [Receive]
_Manage a new connection_
