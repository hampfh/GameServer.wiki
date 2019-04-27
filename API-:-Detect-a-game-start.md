This pulse is recognized by an S for start. Preferably the client would engage in its game loop when it receives this command. Before this, it would be impractical to start since it would make all clients run out of sync and therefore losing the whole point of having a multiplayer. 

In order to trigger this command from the server side read more about the [Server commands](../wiki/Server-commands)

**Node:** This call does not have any direct effect on the server itself and no tasks will be changed on the server side. The command is rather meant as a way to send a signal to the client. In the end, it is totally up to the client itself to interpret this and do something with it.

### Start call
```
{0|S}
```