### Client 
- абстрактный класс реализующий базовую функциональность клиента.
***

### Свойства
`int id` - уникальный идентификатор клиента. Назначается разработчиком через принятие подключение методом ApprovalConnection.Approve() при запросе авторизации. После этого становится ReadOnly

`string name` - имя клиента (обычно задается при авторизации, но можно и позже). Используется для краткое имя видимое другими клиентами
 
***

### Методы
`void SetFrameRate(int frameRate)` - установить фрейм рейт (число тиков в секунду)
* int frameRate - целевое число тиков в секунду (рекомендуются значения 10-25)


`void AddClient(Client client)` - перенести клиента в текущий инстанс (на клиенте сработает событие входя в инстанс) 
* Client client - базовый абстрактный класс клиента
* Object obj - (опционально) дополнительный объект ассоциируемый с экземпляром соединения клиента


`void RemoveClient(lient client)` - удаление клиента
* Client client - базовый абстрактный класс клиента


`void RemoveClientEntities(lient client)` - удаление всех сетевых сущностей указанного клиента
* Client client - базовый абстрактный класс клиента


`SendMessageToAll(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`SendMessageToAll(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(Client client, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* Client client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* byte[] data - пользовательское сообщение в виде массива байт
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(CClient client, byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
* Client client - базовый абстрактный класс клиента
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* GalaxyDeliveryType deliveryType - способ доставки сообщений


`void SyncWorld(Client client)` - принудительная синхронизация состояния всех сетевых сущностей у конкретного клиента
* Client client - базовый абстрактный класс клиента - экземпляр соединения клиента
***

### Абстрактные методы
`void Start()` - Вызывается при успешной инициализации


`void Update()` - Вызывается каждый сетевой кадр (аналог Update unity)


`void InMessage(byte code, byte[] data, Client client)` - новое входящее сообщение
* code - пользовательский код сообщения
* data - массив байт отправленный пользователем
* client- кто отправил сообщение


`void IncomingClient(Client client)` - вызывается при входе клиента в инстанс
* client - базовый абстрактный класс клиента


`void OutcomingClient(Client client)` - вызывается при выходе клиента из инстанса
* client - базовый абстрактный класс клиента


`void Close()` - Вызывается при закрытие инстанса

***
### Виртуальные методы

`byte[] InstanceInfo` - вызывается при запросе клиентом информации о инстансе
* return byte[] - массив байт с дополнительной информацией прикладываемой к ответу для клиента


***
Страница редактировалась при актуальной версии ядра 0.5
