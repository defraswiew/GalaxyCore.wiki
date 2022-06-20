### Instance
- An abstract class that implements basic functionality for creating rooms, locations, worlds, systems, and other entities that group clients for timed interaction. It is considered part of the Hi level API and is not required to be implemented.

***

### Properties
`int Id` - unique identifier of the current instance, assigned automatically by the server (read only)

`int Owner` - The id of the entity owner. The client with the corresponding id will think of itself as the host. This mechanism is needed for a non-authoritarian model. For authoritarian modes this value is usually not used. (read only)

`AutoChangeOwner` - automatic transfer of ownership when the client exits.

`string Name` - Public display name

`byte Type` - Custom byte label, for easy identification of instance type

`int MaxClients` - Maximum allowed number of clients

`bool AutoClose` - Whether to close the instance automatically in case of absence of clients

`int FrameRate` - number of network ticks per second (read only)

`float Time.DeltaTime` - time elapsed since the last network tick (in seconds)

`float Time.Time` -  time of existence of the instance (in seconds)

[NetEntityManager](https://github.com/defraswiew/GalaxyCore/wiki/NetEntityManager) `Entities` - Network Entity Manager

`string Password` - password required to log in to the instance. If no value is set, no password is required

`bool Visible` - whether the instance is publicly visible

`bool AutoUpdateClientsInfo` - Whether to allow customers to automatically keep customer data up to date around 

`ConcurrentDictionary<BaseClient, object> Clients` - Client Collection
 
 
***

### Methods
`void SetFrameRate(int frameRate)` - set the frame rate (number of ticks per second)
* int frameRate - target number of ticks per second (10-25 values are recommended)


`void AddClient(BaseClientclient,Object obj = null)` - Add a client to the instance. 
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient - the base abstract client class
* Object obj - (optional) additional object associated with the client connection instance


`void RemoveClient(BaseClient client)` - client removal 

`BaseClient GetClientById(int id)` - Receiving a customer on an id within the current instance
* int  - client id

`void RemoveClientEntities(BaseClient client)` - deleting all network entities of a specified client


`SendMessageToAll(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - send a message to all clients in the instance
* byte code - custom message code
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - user message (heir of BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - way of delivering messages


`SendMessageToAll(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - send a message to all clients in the instance
* byte code - custom message code
* byte[] message - user message as an array of bytes
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - way of delivering messages


`void SendMessageToAllExcept(BaseClient client, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - send a message to all clients in the instance
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* byte[] data - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(BaseClient client, byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client)BaseClient - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SyncWorld(BaseClient client)` - принудительная синхронизация состояния всех сетевых сущностей у конкретного клиента
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient - базовый абстрактный класс клиента - экземпляр соединения клиента

`void ChangeOwner()` - смена владельца на случайного

`void ChangeOwner(BaseClient client)` - смена владельца на указанного клиента. Если положить null то владельцем будет назначен сервер


***

### Абстрактные методы
`void Start()` - Вызывается при успешной инициализации


`void Update()` - Вызывается каждый сетевой кадр (аналог Update unity)


`void InMessage(byte code, byte[] data, BaseClient client)` - новое входящее сообщение
* code - пользовательский код сообщения
* data - массив байт отправленный пользователем
* client- кто отправил сообщение 


`void Close()` - Вызывается при закрытие инстанса

***
### Виртуальные методы

`void IncomingClient(BaseClient client)` - вызывается при входе клиента в инстанс
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient - базовый абстрактный класс клиента

`byte[] InstanceInfo` - вызывается при запросе клиентом информации о инстансе
* return byte[] - массив байт с дополнительной информацией прикладываемой к ответу для клиента


`void OutcomingClient(BaseClient client)` - вызывается при выходе клиента из инстанса
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient - базовый абстрактный класс клиента
***
Страница редактировалась при актуальной версии ядра 0.9.1
