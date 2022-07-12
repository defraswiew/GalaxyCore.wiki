### ChatChannel
- A class that describes the functionality of the chat channel. 
***

### Свойства
`string Name` - Publicly visible channel name.

`int Id` - Unique channel id. Assigned automatically

### Methods
`void SetPostProcesing(Func<ChatMessage, ChatMessage> postProcessing)` - Allows you to set a function to be called before sending a message to the channel. Usually used to censor, or otherwise manipulate the message.


`void SetEnable(bool enable)` - Allows you to enable or disable chat without deleting it

`void AddClient(BaseClient client, bool send = true)` - Adds a client to the channel. 
* BaseClient client - target client
* bool send - Whether to send a message to the client and everyone else when a new member enters 

`void RemoveClient(BaseClient client, bool send = true)` - Remove a member from the chat channel
* BaseClient client - target client
* bool send - whether to send information about the removal to all participants

`void SendMessage(ChatMessage message, BaseClient baseClient = null)` - Sending a message to a channel
* BaseClient baseClient - On behalf of whom to send the message. If no sender is specified, the message will be sent on behalf of the server.
* ChatMessage message - outgoing message

***
The page was edited with the current kernel version 0.9.8
