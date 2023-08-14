Do you want to convert worlds or single entities to or from JSON/binary and back? No problem! With the persistence package, you can store and reload your world states with little effort and injectable logic.

# JSON

JSON is the ultimate data exchange format. If you don't know it, you should really catch up. The usage is very very simple and flexible. Take a look at the [git-example project](https://github.com/genaray/Arch.Extended/blob/master/Arch.Extended.Sample/Game.cs#L74) or check out the example!

```csharp
// Initialize the Serializer, and inject custom ones to handle classes or structs in a specific way.
ArchSerializer.Initialize(new SpriteSerializer{GraphicsDevice = GraphicsDevice});

var worldJson = ArchSerializer.Serialize(_world);   // Serialize your world to a json-string
_world = ArchSerializer.Deserialize(worldJson);     // Deserialize it from a json-string.

var entityJson = ArchSerializer.Serialize(someEntity);  // Serialize single Entity to json.
ArchSerializer.Deserialize(_world, someEntity);         // Entity is being deserialized to the given world. 
```

# Binary
> WIP - Coming soon.