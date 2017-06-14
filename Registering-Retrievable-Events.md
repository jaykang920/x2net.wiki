## Registering Retrievable Events

When your x2clr application is distributed across processes and receives serialized events through network, x2clr should be able to create a new event instance out of its event type identifier. In this case, you need to register the events you want to retrieve from serialized stream to `EventFactory`.

When there is only a few events to retrieve, you can register them to `EventFactory` with their runtime types as generic parameters:

```csharp
    EventFactory.Register<MyEvent>();
```

If you have fairly many events to be retrieved, you may use the following method to register all the `Event` subtypes in a given assembly with a single call.

```csharp
    EventFactory.Register(Assembly.Load("My.Shared.Assembly"));
```
