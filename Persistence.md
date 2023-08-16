Do you want to convert worlds or single entities to or from JSON/binary and back? No problem! With the persistence package, you can store and reload your world states with little effort and injectable logic.

Note:
- Single Entity serialization does not support cyclic references and requires custom handling. 
- World serialization can handle cyclic entity references.
- Can not handle cross-world references since those are literally unresolvable. 

# JSON

JSON is the ultimate data exchange format. If you don't know it, you should really catch up. The usage is very very simple and flexible. Take a look at the [git-example project](https://github.com/genaray/Arch.Extended/blob/master/Arch.Extended.Sample/Game.cs#L74) or check out the example!

```csharp
// Initialize the Serializer, and inject custom ones to handle classes or structs in a specific way.
ArchSerializer.Initialize(new SpriteSerializer{GraphicsDevice = GraphicsDevice}, ...);

var worldJson = ArchSerializer.Serialize(_world);   // Serialize your world to a json-string
_world = ArchSerializer.Deserialize(worldJson);     // Deserialize it from a json-string.

var entityJson = ArchSerializer.Serialize(someEntity);  // Serialize single Entity to json.
ArchSerializer.Deserialize(_world, entityJson);         // Entity is being deserialized to the given world. 

// Example Custom Serializer for Sprites
public class SpriteSerializer : IJsonFormatter<Sprite>
{
    public void Serialize(ref JsonWriter writer, Sprite value, IJsonFormatterResolver formatterResolver)
    {
        ...
    }

    public Sprite Deserialize(ref JsonReader reader, IJsonFormatterResolver formatterResolver)
    {
        ...
    }
}
```

Since the package uses UTF8Json under the hood, you can easily extend it at any time. For an insight into how to create custom serializers, check out the [project](https://github.com/neuecc/Utf8Json) itself!

# Binary
> WIP - Coming soon.