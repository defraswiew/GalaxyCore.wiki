### Client 
- абстрактный класс реализующий базовую функциональность клиента.
***

### Свойства
`int id` - уникальный идентификатор клиента. Назначается разработчиком через принятие подключение методом ApprovalConnection.Approve() при запросе авторизации. После этого становится ReadOnly

`string name` - имя клиента (обычно задается при авторизации, но можно и позже). Используется для краткое имя видимое другими клиентами
 
[Instance](https://github.com/defraswiew/GalaxyCore/wiki/Instance) ` instance` - ссылка на инстанс в котором находится клиент (может быть null) ReadOnly

`ClientStatistic statistic` - статистические данные клиента

`int timeConnected` - время с авторизации в секундах

***

### Методы

`SendMessage(byte code, BaseMessage message, GalaxyDeliveryType deliveryType)` - отправить сообщение текущему клиенту
* byte code - пользовательский код сообщения
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message - пользовательское сообщение (наследник BaseMessage) 
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений


`SendMessage(byte code, byte[] message, GalaxyDeliveryType deliveryType)` - отправить сообщение текущему клиенту
* byte code - пользовательский код сообщения
* byte[] message - пользовательское сообщение в виде массива байт
* [GalaxyDeliveryType](https://github.com/defraswiew/GalaxyCore/wiki/GalaxyDeliveryType) deliveryType - способ доставки сообщений



`void SendError(byte code)` - отправить клиенту сообщение об ошибке
* byte code- пользовательский код ошибки


`void Disconnect()` - отключить клиента

`List<NetEntity> GetUserEntities()` - получить список всех сетевых сущностей пренадлежащих клиенту
 

***
### Виртуальные методы

`byte[] GetBaseData()` - вызывается при запросе информации о клиенте (обычно это ид и имя)
* return byte[] - дополнительный набор данных которые нужно приложить к ответу

***
### Абстрактные методы

`void OnDisconnected()` - вызывается при отключении пользователя
 
***
Страница редактировалась при актуальной версии ядра 0.8.1
