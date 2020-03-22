краткий гайд по осуществлению авторизации и регистрации

 
## Авторизация
**с стороны клиента**

`GalaxyApi.connection.Connect(BaseMessage message);`  
* [BaseMessage](https://github.com/defraswiew/GalaxyCore/wiki/BaseMessage) message -Данные авторизации в виде  пользовательского класса с данными наследующего BaseMessage

`GalaxyApi.connection.Connect(byte[] data);`
* byte[] data -Данные авторизации в виде  массива байт

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследник BaseMessage.

в случае успешного коннекта будет вызвано событие `GalaxyEvents.OnGalaxyConnect.`

в качестве входного аргумента события следует ожидать `byte[] message`.
Это данные отправленные методом `approvalConnection.Approve` с серверной стороны.
в случае если данные были отправлены в виде BaseMessage необходимо их десериализовать


**с стороны сервера**

Сообщение с запросом авторизации будет передано в серверное событие `GalaxyEvents.OnGalaxyConnect (ApprovalConnection approvalConnection, byte[] data)`

для авторизации клиента необходимо вызвать approvalConnection.Approve

для запрета авторизации approvalConnection.Deny

пример кода 


> private void OnGalaxyConnect(ApprovalConnection approvalConnection, byte[] data)
>         {
>             MessageAuth message = MessageAuth.Deserialize<MessageAuth>(data);

>             if (проверяем логин и пароль взятый из message)

>             {

>                 MessageApproval response = new MessageApproval(); 

>                 response.name = (назначаем имя взятое из бд);

>                 int clientID = (назначаем ид из бд);

>                 ExampleClient client = new ExampleClient(); // Создаем собственную реализацию клиента (наследник Client)

>                 client.name =  response.name;             
>    
>                 approvalConnection.Approve(response, clientID, client);  
>               
>             }

>             else

>             {          
>     
>                 approvalConnection.Deny(1, "Нам не нравится ваш логин");

>             }

>         }



## Registration
**Запрос на регистрацию**

 `GalaxyApi.connection.Registration(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследника BaseMessage.


## Ответ на регистрацию / авторизацию ##
В качестве ответа будет выступать событие 
`GalaxyEvents.OnGalaxyApprovalResponse(byte code, string error);`
код и строка это произвольные данные отправленные с серверной стороны для информирования клиента о статусе ошибки авторизации или же регистрации. Так же в случае успешной регистрации будет вызвано тоже событие, т.к успешная регистрация не подразумевает автоматическую последующую авторизацию.

со стороны сервера будет вызвано событие GalaxyEvents.OnGalaxyRegistration(ApprovalConnection approvalConnection, byte[] data) 