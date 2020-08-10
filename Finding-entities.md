One of the ways to find specific entities is to use 

```csharp
Entity.FindAllByBuilder<T>() // where T is derived from Builder type
```

It is like **FindObjectsOfType**, but faster and works with Ceres ECL Entities. It will find all entities, which was made with specified **Builder** class type. 

For example, if you have **PlayerBuilder**, it will return you all entities of players. And after this, you able to use these entities components for your needes - fill or read some data etc.