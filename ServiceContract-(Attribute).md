The ServiceContractAttribute is for communicate services between client and server when you add a class that implemented one or more interfaces SignalGo find ServiceContractAttribute over your service class or interface to make service methods and skip another.

If your service interface have implemented another interfaces signalGo dont ignore base interfaces methods, signal Go just ignore parent of interface and classes that don't have ServiceContractAttribute.

For Example:
```csharp
    [SignalGo.Shared.DataTypes.ServiceContract("TestServerModel")]
    public interface ITestServerModel
    {
        Tuple<string> HelloWorld(string yourName);
    }
```

In this interface we have a ServiceContractAttribute top of our class and her name is "TestServerModel" and have one method.

If we have this:
```csharp
    public interface ITestServerModelBase
    {
        Tuple<bool> Logout(string yourName);
    }

    [SignalGo.Shared.DataTypes.ServiceContract("TestServerModel")]
    public interface ITestServerModel : ITestServerModelBase
    {
        Tuple<string> HelloWorld(string yourName);
    }


    public interface ITestServerModelParent : ITestServerModel
    {
        Tuple<bool> Login(string yourName);
    }
```

We have 2 methods for our service:
Logout,HelloWorld

Why "Login" method is not inside our service-level?
because our ServiceContract attribute is top of "ITestServerModel" interface and "Login" method is outside of service contract-level, is in him parent not her child or himself.