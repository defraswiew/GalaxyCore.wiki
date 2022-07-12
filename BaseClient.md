### BaseClient 
- an abstract class that implements the client's basic functionality
***

### Properties
`int Id` - Unique identifier of the client. It is assigned by the developer by accepting the connection using the ApprovalConnection.Approve() method when requesting authorization. After that it becomes ReadOnly

`string Name` - Client name (usually set during authorization, but can be set later). Used for short name visible to other clients

`string IP` - The client's IP address. Read only
 
[Instance](https://github.com/defraswiew/GalaxyCore/wiki/Instance) ` Instanse` - reference to the instance where the client is located (can be null) ReadOnly

`ClientStatistic Statistic` - Client's network statistics

`int TimeConnected` - time since authorization in seconds

`Dictionary<int, NetEntity> Entities` - Contains a list of entities belonging to the user. Read Only
 
***

### Методы

`SendMessage(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - send a message to a client
* byte code - custom message code
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - user message (heir of BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - way of delivering messages


`SendMessage(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - send a message to a client
* byte code - custom message code
* byte[] message - user message as an array of bytes
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - way of delivering messages


`void SendError(byte code)` - send an error message to the client
* byte code- user error code


`void Disconnect()` - Shut down the client

`List<NetEntity> GetUserEntities()` - get a list of all network entities belonging to the client
 
`bool IsVisibleEntity (int netID)` - Allows you to know whether the client sees the entity or not.
* int netID - target entity identifier
***
### Virtual methods
`void OnConnected()` - Called after the client is fully initialized and connected
`byte[] GetBaseData()` - Called when requesting information about a client
* return byte[] -  an additional set of data to be attached to the answer

***
### Abstract methods

`void OnDisconnected()` - Called when a user is disconnected
 
***
The page was edited with the current version of the kernel 0.8.1
