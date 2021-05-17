### Instance
- абстрактный класс реализующий базовую функциональность для создания комнат, локаций, миров, систем, и прочих сущностей группирующих клиентов для рантайм взаимодействия. Считается частью Hi level API и не является обязательным к реализации.

***

### Свойства
`int Id` - уникальный идентификатор текущего инстанса, назначается сервером автоматически  (read only)

`int Owner` - Ид клиента создавшего инстанс (read only)

`AutoChangeOwner` - авто назначение нового владельца комнаты (если используется не авторитарная модель)

`string Name` - публично видимое имя

`byte Type` - тип указанный при создании (для упрощения идентификации)

`int MaxClients` - максимально допустимое число клиентов

`bool AutoClose` - закрывать ли инстанс автоматически в случае отсутствия клиентов

`int FrameRate` - число сетевых тиков в секунду (read only)

`float Time.DeltaTime` - время прошедшее с последнего сетевого тика (в  секундах)

`float Time.Time` - время существования инстанса (в секундах)

[NetEntityManager](https://github.com/defraswiew/GalaxyCore/wiki/NetEntityManager) `entities` - менеджер работы с сетевыми сущностями

`string Password` - пароль на вход (если ="" вход свободный)

`bool Visible` - является ли инстанс видимым

`bool AutoUpdateClientsInfo` - разрешить ли клиентам автоматическую поддержку актуальности данных о клиентах вокруг
 
[PhysWorld](https://github.com/defraswiew/GalaxyCore/wiki/PhysWorld) ` Physics ` - физическое представление мира внутри инстанса

`ConcurrentDictionary<BaseClient, object> Clientse` - Клиенты внутри инстанса

`NetEntityManager Entities` - Менеджер сетевых сущностей
 
***

### Методы
`void SetFrameRate(int frameRate)` - установить фрейм рейт (число тиков в секунду)
* int frameRate - целевое число тиков в секунду (рекомендуются значения 10-25)


`void AddClient(BaseClientclient,Object obj = null)` - перенести клиента в текущий инстанс (на клиенте сработает событие входя в инстанс) 
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient- базовый абстрактный класс клиента
* Object obj - (опционально) дополнительный объект ассоциируемый с экземпляром соединения клиента


`void RemoveClient(BaseClient client)` - удаление клиента
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient- базовый абстрактный класс клиента

`BaseClient GetClientById(int id)` - Получение клиента по ид в рамках текущего инстанса
* int  - ид клинта

`void RemoveClientEntities(BaseClient client)` - удаление всех сетевых сущностей указанного клиента
* [BaseClient](https://github.com/defraswiew/GalaxyCore/wiki/Client) BaseClient- базовый абстрактный класс клиента


`SendMessageToAll(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`SendMessageToAll(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение всем клиента в инстансе
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`void SendMessageToAllExcept(BaseClient client, byte code, byte[] data, GalaxyDeliveryType deliveryType)` - отправка сообщения всем клиентам кроме указанного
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
