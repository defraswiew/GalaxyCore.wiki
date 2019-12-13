Клиентская сторона содержит следующие публичные методы

# Секция Connection
## Connect
**Подключение к серверу**

`GalaxyApi.connection.Connect(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследник BaseMessage.

в случае успешного коннекта будет вызвано событие `GalaxyEvents.OnGalaxyConnect.`

в качестве входного аргумента события следует ожидать `byte[] message`.
Это данные отправленные методом `approvalConnection.Approve` с серверной стороны.

## Registration
**Запрос на регистрацию**

 `GalaxyApi.connection.Registration(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследника BaseMessage.
