### GalaxyEvents
 
- Server events

namespace GalaxyCoreServer.Api
***
### Events
`void OnGalaxyConnect(ApprovalConnection approvalConnection, byte[] data)` - Incoming authorization request
* ApprovalConnection approvalConnection - unauthorized connection from which the request came
* byte[] data - set of data attached by the client to the request.


`void OnGalaxyRegistration(ApprovalConnection approvalConnection, byte[] data)` - incoming registration request. You can do without this event by registering clients through authorization.
* ApprovalConnection approvalConnection - unauthorized connection from which the request came
* byte[] data - set of data attached by the client to the request.

`void OnGalaxyDisconnect(BaseClient client)` - Disconnecting the client. Called after calling OnDisconnected in the client instance.


`Instance OnGalaxyInstanceCreate(byte type, byte[] data, Client clientConnection)` - Called when receiving a request from a client to create a new instance. It is mainly used to override the underlying logic to its own implementation
* BaseClient client - client who requested the creation of
* byte[] data - set of data attached by the client to the request.
* byte type - is usually used to specify the type of instance, but can be used for any purpose.
* return Instance - The class that will be used to represent this instance. If you return null, the regular logic will be used.

`NetEntity OnNetEntityInstantiate(string name, byte[] data, Client clientConnection)` - Called when a request is received from a client to create a network entity. It is used mainly to use a specific implementation of the network entity. If null is sent then normal logic will be used.
* BaseClient client - client who requested the creation of
* byte[] data - set of data attached by the client to the request.
* string name - Entity text identifier. Usually used to match a game object, but can be used for other purposes as well.
* return NetEntity - class inheriting NetEntity.Allowed null 
***
The page was edited with the current version of the kernel 0.9.8
