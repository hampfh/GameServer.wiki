The remote console enables the server hoster to create its own third-party software to control, communicate and listen remotely through the rcon port. To enable rcon find the `server.conf` file and change `rcon.enable` property to true. Then set an appropriate password and port for the rcon.

## Connecting to server
For the third party client to connect with rcon it has to connect to the correct host and port. After a successful connect the first message out must be the required password. If the password the client sends does not match the server password, the third party client will not be granted access to the server.

## Communicating with server
After the third party client has been granted access to the server communication works as expected, when client issues a command the server will try to perform it if it's valid and then return with a response to the client.

## Rcon example
The following example is written in python but could be applied in any language wanted.  
**Note:** For more examples on how to implement rcon for your server take a look at the [example folder](https://github.com/Hampfh/GameServer/tree/master/examples) in the repository.
```python
import socket

# Script built for python 3.7.3
# Date 08/04/2019

def Connect():
    print("Connection...")
    HOST = '127.0.0.1'
    PORT = 15001
    PASSWORD = 'test'
    
    sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
    # Connect to server
    try:
        sock.connect((HOST, PORT))
        sock.send(bytearray(PASSWORD, 'utf-8'))
        data = sock.recv(1024)
        print(data)
        # Test if server accepts the connection
        try:
            sock.send(b'ping')
            sock.recv(1024)
        except:
            print("Connection refused")
            return -1
    except:
        print("Connection refused")
        return -1
    return sock
    
def main():
    data = ""

    sock = Connect()
    if (sock == -1):
        return

    # Loop
    while True:
        print("Write your command")
        result = input()
        if (len(result) < 1):
            print("To short command")
            continue
        print("Sending " + result)
        try:
            sock.send(bytearray(result, 'utf-8'))
            data = sock.recv(1024)
        except:
            print("Connection lost")
            break
        if (len(data) > 1):
            print("Received ", data)

    input("Press any key to continue")

main()
```