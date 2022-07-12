### ChatChannel
- A class that describes the functionality of the chat channel. 
***

### Свойства
`string Name` - Publicly visible channel name.

`int Id` - Unique channel id. Assigned automatically

### Methods
`void SetPostProcesing(Func<ChatMessage, ChatMessage> postProcessing)` - Allows you to set a function to be called before sending a message to the channel. Usually used to censor, or otherwise manipulate the message.


`void SetEnable(bool enable)` - Allows you to enable or disable chat without deleting it

`void AddClient(BaseClient client, bool send = true)` - Allows you to enable or disable chat without deleting it


***
The page was edited with the current kernel version 0.9.8
