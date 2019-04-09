When a client has disconnected the server will notify all remaining clients about this. A disconnect-call is symbolized by a D. The call, of course, comes with an id of the disconnected client. Here is what the call looks like, where `client_id` would be replaced with the id of the client.   
### Disconnection call
```
{client_id|D}
```