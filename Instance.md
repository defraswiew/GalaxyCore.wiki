### Instance
- абстрактный класс реализующий базовую функциональность для создания комнат, локаций, миров, систем, и прочих сущностей группирующих клиентов для рантайм взаимодействия. Считается частью Hi level API и не является обязательным к реализации.

***

### Свойства
`int id` - уникальный идентификатор текущего инстанса, назначается сервером автоматически  (read only)

`int owner` - Ид клиента создавшего инстанс (read only)

`string name` - публично видимое имя

`byte type` - тип указанный при создании (для упрощения идентификации)

`int maxClients` - максимально допустимое число клиентов

`bool autoClose` - закрывать ли инстанс автоматически в случае отсутствия клиентов

`int frameRate` - число сетевых тиков в секунду (read only)

`float Time.deltaTime` - время прошедшее с последнего сетевого тика (в  секундах)

`float Time.time` - время существования инстанса (в секундах)

[NetEntityManager](https://github.com/defraswiew/GalaxyCore/wiki/NetEntityManager) `entities` - менеджер работы с сетевыми сущностями

`string password` - пароль на вход (если ="" вход свободный)

`bool visible` - является ли инстанс видимым

`bool autoUpdateClientsInfo` - разрешить ли клиентам автоматическую поддержку актуальности данных о клиентах вокруг
 
[PhysWorld](https://github.com/defraswiew/GalaxyCore/wiki/PhysWorld) ` physics ` - физическое представление мира внутри инстанса
 
***

### Методы
`void SetFrameRate(int frameRate)` - установить фрейм рейт (число тиков в секунду)
* int frameRate - целевое число тиков в секунду (рекомендуются значения 10-25)


`void AddClient(Client client,Object obj = null)` - перенести клиента в текущий инстанс (на клиенте сработает событие входя в инстанс) 
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента
* Object obj - (опционально) дополнительный объект ассоциируемый с экземпляром соединения клиента


`void RemoveClient(lient client)` - удаление клиента
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента

`Client GetClientById(int id)` - Получение клиента по ид в рамках текущего инстанса
* int  - ид клинта

`void RemoveClientEntities(lient client)` - удаление всех сетевых сущностей указанного клиента
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента


`SendMessageToAll(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`SendMessageToAll(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(Client client, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* byte[] data - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(Client client, byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client)client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SyncWorld(Client client)` - принудительная синхронизация состояния всех сетевых сущностей у конкретного клиента
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента - экземпляр соединения клиента

`void ChangeOwner()` - смена владельца на случайного

`void ChangeOwner(Client client)` - смена владельца на указанного клиента. Если положить null то владельцем будет назначен сервер


***

### Абстрактные методы
`void Start()` - Вызывается при успешной инициализации


`void Update()` - Вызывается каждый сетевой кадр (аналог Update unity)


`void InMessage(byte code, byte[] data, Client client)` - новое входящее сообщение
* code - пользовательский код сообщения
* data - массив байт отправленный пользователем
* client- кто отправил сообщение


`void IncomingClient(Client client)` - вызывается при входе клиента в инстанс
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента


`void OutcomingClient(Client client)` - вызывается при выходе клиента из инстанса
* [Client](https://github.com/defraswiew/GalaxyCore/wiki/Client) client - базовый абстрактный класс клиента


`void Close()` - Вызывается при закрытие инстанса

***
### Виртуальные методы

`byte[] InstanceInfo` - вызывается при запросе клиентом информации о инстансе
* return byte[] - массив байт с дополнительной информацией прикладываемой к ответу для клиента


***
Страница редактировалась при актуальной версии ядра 0.8.1
