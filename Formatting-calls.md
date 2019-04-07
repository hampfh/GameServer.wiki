# Formatting calls
To be able to use the server the client and the server need to communicate within the same format. The way this is handled is very straight forward. When the client sends it's message the message may only contain the following characters:

### Allowed characters:
* All letters between a and z, both lower- and uppercased
* All numbers
* Slash `/`
* Parentheses `( )`
* Other allowed characters are: `< > = : ; &`
### Allowed characters (Regex):
`[a-zA-Z0-9\/\(\)&:;=<>]`

***


## Receiving format:
The server separates all commandes from each client to make it as easy for the client to handle and interpret the data. Every client's commands are stored withing curlybrackets `{}`. The first data from each client is always the id of the client. Every command is separated with the `|` symbol. 

Structure of incoming message
`{client_id|data|data...}`

### Example:
This is an incoming message from two clients. First client has id 2 and second client has id 1. Each of the clients has some data with them, in this case the client bring their x and y position.
> {2|Px4|Py20}{1|Px2|Py20}

***

## Sending format:
Sending data is even easier. Since the server is the application keeping track of all the clients the client can simple just send their commands without assigning any id. To continue on the receiving example the client would send a string like this:
### Example:
> Px2|Py20
