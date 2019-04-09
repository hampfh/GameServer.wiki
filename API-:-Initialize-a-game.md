To initialize a game use the server function [**/Start**](). This will trigger an API call to all clients with a start pulse. This pulse is recognized by an S for start. Preferably the client would engage in its game loop when it receives this command. Before this, it would be impractical to start since it would make all clients run out of sync and therefore losing the whole point of having a multiplayer. 

### Start call
```
{0|S}
```