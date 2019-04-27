This command is a pause request sent from the server. Then the client receives this it should preferably halt it's currently running game loop and wait for further instructions from the server. However, the client should not stop sending data to the server when paused since the server will interpret this as inactivity and drop the client. The client should instead send empty packages when in pause mode to keep the connection going but without changing the currently paused game. 

In order to trigger this command from the server side read more about the [Server commands](../wiki/Server-commands)

**Node:** This call does not have any direct effect on the server itself and no tasks will be changed on the server side. The command is rather meant as a way to send a signal to the client. In the end, it is totally up to the client itself to interpret this and do something with it.

### Call
```
{0|P}
```