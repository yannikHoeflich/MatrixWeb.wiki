# Initialize
MatrixWeb has two interface to initialize, both service and screen: `IInitializable` and `IAsyncInitializable`.

You can already tell the diffrence by the name. `IAsyncInitializable` initializes asynchronous.

Some services have to be initialized, for example the ConfigService. Thats why you can only use them in the `void Init()` or `Task InitAsync()` method.

`IInitializable`:
```cs
public class MyService : IService, IInitializable{

    public ConfigLayout ConfigLayout { get; } = ConfigLayout.Empty;

    public InitResult Init(){
        // your code.
        return InitResult.Success;
    }
}
```

`IAsyncInitializable`:
```cs
public class MyService : IService, IAsyncInitializable{

    public ConfigLayout ConfigLayout { get; } = ConfigLayout.Empty;

    public async Task<InitResult> InitAsync(){
        // your code.
        return InitResult.Success;
    }
}
```