### Messenger implements this interface:

```csharp
// Messenger Interface
public interface IMessenger
{
    // Subscribe callback to receive a payload
    // Predicate to filter the payload (optional)
    void Subscribe<T>(Action<T> callback, Predicate<T> predicate = null);

    // Unsubscribe the callback from receiving the payload 
    void Unsubscribe<T>(Action<T> callback);

    // Publish the payload to its subscribers
    void Publish<T>(T payload);
}
```