It's up to the clients itself to determine if a client is new or not. When receiving data the client will have to check if the id is recognized from earlier or not. Since the server relies on the clients sending something every iteration the clients will directly see if a new connection appears.  

It is recommended to store all id's of other clients in order to determine if an id is new or not.