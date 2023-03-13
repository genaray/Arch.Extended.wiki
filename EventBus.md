To decouple code and outsource logic using events, `Arch.Extended` has the EventBus. The special feature here, it is completely source generated and therefore as fast as native method calls. And it can even be inlined.

# Code sample
```csharp

public class SomeEventHandler{

   [Event(order: ...)]
   public static void OnShootFireBullets(ref ShootEvent event){  // ref, none, in supported and all types as a event. Only one param!
      // Do stuff
   }
   ...
}

public class SomeOtherHandler{
   
   [Event(order: ...)]
   public static void OnShootUpdateNetwork(ref ShootEvent event){  
      // Do stuff
   }
   ...
}

var shootEvent = ...;
EventBus.Send(ref shootEvent); // Broadcasts the event to all annotated static methods wherever they are.
```
