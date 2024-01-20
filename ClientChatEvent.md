# ClientChatEvent

ClientChatEvent is triggered when the client has a chat message.

This event is not cancelled.

## Event Class
```csharp
mods.eventtweaker.event.ClientChatEvent
```

## Event manager call
This code calls an event handler of ClientChat event.
```csharp
events.onClientChat(function(event as ClientChatEvent) {
    
});
```
## ZenGetters/ZenSetters
The following information can be retrieved/set during the event:

| ZenGetters | type|
| :------- | ------- |
|getMessage() | string |
|getOriginalMessage()| string |

| ZenSetters|
| :------- |
|setMessage(message as string)|













