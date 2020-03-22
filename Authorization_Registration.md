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

` private void OnGalaxyConnect(ApprovalConnection approvalConnection, byte[] data)
        {
            MessageAuth message = MessageAuth.Deserialize<MessageAuth>(data); //преобразовывем массив байт в читабельное сообщение            
            //тут нам следовало бы провести какую либо проверку правильности логина и пароля
            //Но сейчас мы не станем этого делать, и просто разрешить соеденение всем в чьих логинах содержится test
            if (message.login.Contains("test"))
            {
                MessageApproval response = new MessageApproval(); //Создадим пакет который мы отправим клиенту вместе с разрешением коннекта
                response.name = message.login;
                int clientID = Tools.GetNewID(); // Получаем ид
             
               // ClientConnection connection; // Раз мы решили авторизировать клиента, то следует создать уже постоянное соеденение
                ExampleClient client = new ExampleClient(); // Создаем собственную реализацию клиента
                client.name = message.login;
                // возвращяем данные вместе с разрешением, так же мы получим уже рабочий экземпляр авторизированного соеденения 
                // так же приклепляем собственную реализацию клиента, для того что бы в бущем, можно было её оперативно получить из коннекшена
                approvalConnection.Approve(response, clientID, client);
                
            }
            else
            {
                //Ну а раз test в логине не нашлось, то соеденение не разрешаем
                //Тут нам нужно отправить два оргумента
                // первый это код ошибки, вы можете указать его любым, от вернется клиенту для дайнейшей обработки
                // второй это читабельное сообщение об ошибки, впрочим это не обязательно
                approvalConnection.Deny(1, "Нам не нравится ваш логин");
            }
        }`

## Registration
**Запрос на регистрацию**

 `GalaxyApi.connection.Registration(BaseMessage OR byte[]);`

в качестве аргумента следует отправлять данные авторизации, в виде массива байт или же класс наследника BaseMessage.


## Ответ на регистрацию / авторизацию ##
В качестве ответа будет выступать событие 
`GalaxyEvents.OnGalaxyApprovalResponse(byte code, string error);`
код и строка это произвольные данные отправленные с серверной стороны для информирования клиента о статусе ошибки авторизации или же регистрации. Так же в случае успешной регистрации будет вызвано тоже событие, т.к успешная регистрация не подразумевает автоматическую последующую авторизацию.

со стороны сервера будет вызвано событие GalaxyEvents.OnGalaxyRegistration(ApprovalConnection approvalConnection, byte[] data) 