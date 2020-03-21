### GalaxyEvents
 
- класс содержащий набор серверных событий

пространство имен GalaxyCoreServer.Api
***
### События
`void OnGalaxyConnect(ApprovalConnection approvalConnection, byte[] data)` - пришел запрос на авторизацию
* ApprovalConnection approvalConnection - не авторизированное подключение
* byte[] data - набор данных приложенных клиентом к запросу.


`void OnGalaxyRegistration(ApprovalConnection approvalConnection, byte[] data)` - пришел запрос на регистрацию
* ApprovalConnection approvalConnection - не авторизированное подключение
* byte[] data - набор данных приложенных клиентом к запросу.

`void OnGalaxyDisconnect(Client client)` - клиент отключился
* Client client - клиент который решил отключиться


`Instance OnGalaxyInstanceCreate(byte type, byte[] data, Client clientConnection)` - создается новый инстанс, используется главным образом для переопределения стандартного инстанса собственным
* Client client - клиент который запросил создание
* byte[] data - набор данных приложенных клиентом к запросу.
* byte type- тип инстанса, для упрощения идентификации
* return Instance - класс наследующий Instance. Допускается null 

`NetEntity OnNetEntityInstantiate(string name, byte[] data, Client clientConnection)` - создается новая сущность, используется главным образом для переопределения стандартного NetEntity  на собственную реализацию
* Client client - клиент который запросил создание
* byte[] data - набор данных приложенных клиентом к запросу.
* string name- имя сущности (имя префаба)
* return NetEntity - класс наследующий NetEntity.Допускается null 
***
Страница редактировалась при актуальной версии ядра 0.5
