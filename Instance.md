### Instance
- абстрактный класс реализующий базовую функциональность для создания комнат, локаций, миров, систем, и прочих сущностей группирующих клиентов для рантайм взаимодействия. 

***

### Свойства
`int id` - уникальный идентификатор текущего инстанса, назначается сервером автоматически  (read only)

`int owner` - Ид клиента создавшего инстанс (read only)

`string name` - публичное имя видимое клиентами

`byte type` - тип указанный при создании (для упрощения идентификации)

`int maxClients` - максимально допустимое число клиентов

`bool autoClose` - закрывать ли инстанс автоматически в случае отсутствия клиентов

`int frameRate` - число сетевых тиков в секунду (read only)

`float Time.deltaTime` - время прошедшее с последнего сетевого тика (в  секундах)

`float Time.time` - время существования инстанса (в секундах)

`NetEntityManager entityManager` - менеджер работы с сетевыми сущностями

***

### Методы
`void SetFrameRate(int frameRate)` - установить фрейм рейт (число тиков в секунду)
* int frameRate - целевое число тиков в секунду (рекомендуются значения 10-25)


`void AddClient(ClientConnection clientConnection)` - перенести клиента в текущий инстанс (на клиенте сработает событие входя в инстанс) 
* ClientConnection clientConnection - экземпляр соединения клиента
* Object obj - (опционально) дополнительный объект ассоциируемый с экземпляром соединения клиента


`void RemoveClient(ClientConnection clientConnection)` - удаление клиента
* ClientConnection clientConnection - экземпляр соединения клиента


`void RemoveClientEntitys(ClientConnection clientConnection)` - удаление всех сетевых сущностей указанного клиента
* ClientConnection clientConnection - экземпляр соединения клиента


`SendMessageToAll(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`SendMessageToAll(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(ClientConnection clientConnection, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* ClientConnection clientConnection - исключение при рассылке
* byte code - пользовательский код сообщения
* byte[] data - пользовательское сообщение в виде массива байт
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(ClientConnection clientConnection, byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* ClientConnection clientConnection - исключение при рассылке
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SyncWorld(ClientConnection clientConnection)` - принудительная синхронизация состояния всех сетевых сущностей у конкретного клиента
* ClientConnection clientConnection - экземпляр соединения клиента
***

### Абстрактные классы
`void Start()` - Вызывается при успешной инициализации после создания инстанса 


`void Update()` - Вызывается каждый сетевой кадр (аналог Update unity)


`void InMessage(byte code, byte[] data, ClientConnection clientConnection)` - новое входящее сообщение
* code - пользовательский код сообщения
* data - массив байт отправленный пользователем
* clientConnection - экземпляр соединения клиента


`void IncomingClient(ClientConnection clientConnection)` - вызывается при входе клиента в инстанс
* clientConnection - экземпляр соединения клиента


`void ClietnExit(ClientConnection clientConnection)` - вызывается при выходе клиента из инстанса
* clientConnection - экземпляр соединения клиента


`void Close()` - Вызывается при закрытие инстанса

***
### Виртуальные методы

`byte[] InstanceInfo` - вызывается при запросе клиентом информации о инстансе
* return byte[] - массив байт с дополнительной информацией прикладываемой к ответу для клиента
