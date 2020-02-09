Клиентская сторона содержит следующие публичные методы

# Секция Connection
## Connect
**Подключение к серверу**

`GalaxyApi.connection.Connect(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследник BaseMessage.

в случае успешного коннекта будет вызвано событие `GalaxyEvents.OnGalaxyConnect.`

в качестве входного аргумента события следует ожидать `byte[] message`.
Это данные отправленные методом `approvalConnection.Approve` с серверной стороны.


Сообщение с запросом авторизации будет передано в серверное событие `GalaxyEvents.OnGalaxyConnect (ApprovalConnection approvalConnection, byte[] data)`

для авторизации клиента необходимо вызвать approvalConnection.Approve

для запрета авторизации approvalConnection.Deny
## Registration
**Запрос на регистрацию**

 `GalaxyApi.connection.Registration(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследника BaseMessage.


## Ответ на регистрацию / авторизацию ##
В качестве ответа будет выступать событие 
`GalaxyEvents.OnGalaxyApprovalResponse(byte code, string error);`
код и строка это произвольные данные отправленные с серверной стороны для информирования клиента о статусе ошибки авторизации или же регистрации. Так же в случае успешной регистрации будет вызвано тоже событие, т.к успешная регистрация не подразумевает автоматическую последующую авторизацию.

со стороны сервера будет вызвано событие GalaxyEvents.OnGalaxyRegistration(ApprovalConnection approvalConnection, byte[] data) 