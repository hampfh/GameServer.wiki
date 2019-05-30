The join lobby API call is of sending type which means it will send a request to the server and ask it to move the client to another lobby. This is done by simply adding one parameter to your call which is the name or the id of the lobby the client wants to connect to. In the example below the client would send a request to the server in order to connect to a lobby named `mylobby`. The status message of this operation will be sent back as a api [response message](../wiki/API-:-Response-messages).
### Call
```
{#join|mylobby}
```