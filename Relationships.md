Sometimes you want or need to reference other entities... but what is the best way to do that? You could store your own lists in components, but that is unfortunately always a lot of effort.

That's why there are "Relationships". 

# Code sample
```csharp

// Tag, can also store data.
public struct ParentOf{}

var parent = world.Create();
var childOne = world.Create();
var childTwo = world.Create();

parent.AddRelationship<ParentOf>(childOne);
parent.AddRelationship<ParentOf>(childTwo, new ParentOf(...));

var hasRelationship = parent.HasRelationship<ParentOf>();

ref var parentOfRelation = ref parent.GetRelationship<ParentOf>();
foreach(var child in parentOfRelation){
   ...
}

parent.RemoveRelationship<ParentOf>(childOne);
parent.RemoveRelationship<ParentOf>(childTwo);
```
> Adding a relationship for the first time acts as a structural change for both the source and the target entity
