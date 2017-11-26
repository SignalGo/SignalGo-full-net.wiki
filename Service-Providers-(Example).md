After you learn it [https://github.com/SignalGo/SignalGo-full-net/wiki/ServiceContract-(Attribute)](ServiceContractAttribute) you can create your simple Service with this attribute.

for example we have an interface that is our sevice level methods.

```csharp
    [SignalGo.Shared.DataTypes.ServiceContract("TestServerModel")]
    public interface ITestServerModel
    {
        Tuple<string> HelloWorld(string yourName);
    }

    public class TestServerModel : ITestServerModel
    {
        public Tuple<string> HelloWorld(string yourName)
        {
            return new Tuple<string>("hello: " + yourName);
        }

        public Tuple<bool> Logout(string yourName)
        {
            if (yourName == "hello")
                return new Tuple<bool>(false);
            return new Tuple<bool>(false);
        }
    }
```
document continue comming soon....
