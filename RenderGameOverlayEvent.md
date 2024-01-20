 # RenderGameOverlayEvent

RenderGameOverlayEvent is triggered when rendering the screen

This event is not cancelled.

## Event Class
```csharp
mods.eventtweaker.event.RenderGameOverlayEvent
```

## Event manager call
This code calls an event handler of RenderGameOverlay event.
```csharp
events.onRenderGameOverlay(function(event as RenderGameOverlayEvent) {
    
});
```
## ZenGetters/ZenSetters
The following information can be retrieved/set during the event:

| ZenGetters | type|
| :------- | ------- |
|getPartialTicks() | float |
