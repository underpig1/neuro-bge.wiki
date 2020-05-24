## Multiplayer
_This guide will provide you the foundations of **Server Controllers** to enable you to develop multiplayer games_
### Server Controllers
The **Server Controller** nodes are useful for sending information from a server to a client seamlessly.
###### Inputs:
  - Value
    - _The value to send_
  - Host
    - _The IP address of the host server_
    - (**_Host and port remain the same for both server and clients_**)
  - Port
    - _The port through which to send_
  - Type (Server, Client)
    - _The type of the controller_
###### Outputs:
  - Value
    - _The value received from the client_
#### Server
- _**Servers** provide a host server to which clients may connect and may send and receive messages_
#### Client
- _**Clients** may join any host server and may send and receive messages_
#### Example
- Server
  - Value: `1.0`
  - Host: `0.0.0.0`
  - Port: `1000`
  - Received Value: `0.0`
- Client
  - Value: `0.0`
  - Host: `0.0.0.0`
  - Port: `1000`
  - Received Value: `1.0`

### Multiplayer Servers
While developing for multiplayer can be difficult, Server Controllers and other associated nodes can assist in production. Foundations for multiplayer often consist of rooms for connection, associating players to their respective rooms, and communicating between devices in a timely fashion. Server Controllers can also communicate between programs.