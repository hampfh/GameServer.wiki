# Welcome to the GameServer wiki!

With GameServer you can connect whatever client you'd like and go multiplayer. The server communicates via commands which means that every client needs to emulate the other clients on their own. The application comes with logging library [spdlog](https://github.com/gabime/spdlog) to prevent logging from impacting the performance on a larger scale. The server itself has no limit to the maximum amount of connected clients thus it will simply keep acceppting clients until memory runs out.

The server is written in C++ and utelizes the standard library [winsock2](https://docs.microsoft.com/en-us/windows/desktop/api/winsock2/) for communication between server and client. 

**Note:** As for the current version of the server there is no possibility to change server behavior or configure settings. Settings such as client limit, update frequency, and timeout will be added on a later stage.
