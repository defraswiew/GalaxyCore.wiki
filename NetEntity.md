### NetEntity
- абстрактный класс реализующий базовую функциональность сетевых сущностей таких как, сетевые объекты, игроки, мобы, боты, npc и прочие. Считается частью Hi level API и не является обязательным к реализации.

***

### Свойства
`int netID` - уникальный идентификатор сущности, назначается сервером автоматически  (read only)

`int ownerClientId` - Ид хозяина сущности (если 0 то хозяин сервер)

`Client ownerClient` - Ссылка на класс хозяина (может быть null)

`string prefabName` - имя префаба в unity по которому будет происходить создание объекта

 
[Instance](https://github.com/defraswiew/GalaxyCore/wiki/Instance) ` instance` - ссылка на инстанс в котором находится данная сущность
 

[PhysEntity](https://github.com/defraswiew/GalaxyCore/wiki/PhysEntity)  `physics` - физическое представление (аналог rigidbody)


[Transform](https://github.com/defraswiew/GalaxyCore/wiki/Transform) `transform` - данные положении и ориентации в пространстве

[NetEntityLossOwnerLogic](https://github.com/defraswiew/GalaxyCore/wiki/NetEntityLossOwnerLogic)`  lossOwner`  - выбор логики сущности при потере владельца

`byte[] initData` - расширенный набор данных в виде массива байт, передаваемый клиентам вместе с данными о создании сущности. 

`GalaxyVars  galaxyVars` - менеджер работы с сетевыми переменными.

`bool ignoreNetVisible` - Игнорировать ли механизм сетевой видимости (используется только в InstanceOpenWorldOctree)

`bool searchRangeVisible` - Дальность поиска видимых объектов (используется только в InstanceOpenWorldOctree)

`bool isStatic` - позволяет ввести объект в статичное состояние сократив расходы сервера на его содержание
 
***

### Конструкторы

`NetEntity(Instance instance, GalaxyVector3 position = null, GalaxyQuaternion rotation = null, NetEntityAutoSync syncType = NetEntityAutoSync.position_and_rotation)
`  
* Instance instance - ссылка на инстанс в котором будет создан данный объект
* GalaxyVector3 position - положение в пространстве
* GalaxyQuaternion rotation - ориентация в пространстве
* NetEntityAutoSync syncType - тип автоматической синхронизации
***


### Методы
`void Init()` - инициализация объекта, и начало его синхронизации


`SendMessage(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем экземплярам сущности
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`SendMessage(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем экземплярам сущности
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageExcept(Client client, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - отправить сообщение всем экземплярам сущности кроме экземпляра у указанного клиента
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* byte[] data - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageExcept(CClient client, byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем экземплярам сущности кроме экземпляра у указанного клиента
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void Destory()` - удаляет сущность

`void ChangeOwner(Client client = null)` - Смена владельца сущности на указанного клиента (если null то владельцем становится сервер)

`void ChangeOwnerRandom()` - Смена владельца на случайного с учетом балансировки нагрузки. 

***

### Абстрактные методы
`void Start()` - Вызывается при успешной инициализации


`void Update()` - Вызывается каждый сетевой кадр (аналог Update unity)


`void InMessage(byte code, byte[] data, Client client)` - новое входящее сообщение
* byte code - пользовательский код сообщения
*  byte[] data - массив байт отправленный пользователем
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client- кто отправил сообщение


`void OnDestroy()` - Вызывается при удалении объекта

***

Страница редактировалась при актуальной версии ядра 0.8.1
