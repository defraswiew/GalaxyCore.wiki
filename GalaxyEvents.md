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
* Client client - client who requested the creation of
* byte[] data - set of data attached by the client to the request.
* byte type - is usually used to specify the type of instance, but can be used for any purpose.
* return Instance - The class that will be used to represent this instance. If you return null, the regular logic will be used.

`NetEntity OnNetEntityInstantiate(string name, byte[] data, Client clientConnection)` - создается новая сущность, используется главным образом для переопределения стандартного NetEntity  на собственную реализацию
* Client client - клиент который запросил создание
* byte[] data - набор данных приложенных клиентом к запросу.
* string name- имя сущности (имя префаба)
* return NetEntity - класс наследующий NetEntity.Допускается null 
***
Страница редактировалась при актуальной версии ядра 0.5
