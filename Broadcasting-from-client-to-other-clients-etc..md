SignalGo has a simple and well designed architecture to broadcast messages from client other client(s) or server to client(s). To achieve this you to manage broadcasting system server side. Clients don't have direct access to other clients. This is by design for security reason. That's why you must manage broadcasting system for clients server side.

If you read [Server Provider Examples](https://github.com/SignalGo/SignalGo-full-net/wiki/Service-Providers-%28Server-Side-Example%29) you see that it's trivial to create broadcasting class and service, because this is reverse service level creation. for example in your server services your first created interface and next you created class in server side that implemented service interface and client just need that interface to call methods.

In broadcast service you create interface service and create class in client side that implemented service interface and server just need that interface to call client methods.

C# examples (shared interface service):

```csharp
[SignalGo.Shared.DataTypes.ServiceContract("SignalGoTestClientService", ServiceType.ClientService, InstanceType = SignalGo.Shared.DataTypes.InstanceType.SingleInstance)]
    public interface ISignalGoClientMethods
    {
        void HelloSignalGo(string hello);
        Tuple<string> GetMeSignalGo(string value);
    }
```
In server side you just need register this interface in start connection ([full server connection sample](https://github.com/SignalGo/SignalGo-full-net/wiki/Service-Providers-(Server-Side-Example))):

```csharp
static void Main(string[] args)
        {
            // create instance of your server listener
            SignalGo.Server.ServiceManager.ServerProvider server = new SignalGo.Server.ServiceManager.ServerProvider();
            //register your service class that have implemented methods (not interfaces)
            server.RegisterServerService<TestServerModel>();
            //register your client callback methods to server fo broadcasting system
            server.RegisterClientService<ISignalGoClientMethods>();
            //start your server provider (your server address is important for client to connect)
            server.Start("http://localhost:1132/SignalGoTestService");
            //this code hold windows close and don't let him to close after read one line this will be close.
            Console.ReadLine();
        }
```

In client side you need impelement that service interface and methods for example:

```csharp
    public class ClientCallback : ISignalGoClientMethods
    {
        public Tuple<string> GetMeSignalGo(string value)
        {
            Console.WriteLine("called GetMeSignalGo: " + value);
            return new Tuple<string>("GetMeSignalGo :" + value);
        }

        public void HelloSignalGo(string hello)
        {
            Console.WriteLine("called HelloSignalGo: " + hello);
        }
    }
```

Now the question is How to call clients methods in server?
For this work you need use the OperationContext class to access client and its callbacks.
For example in your server side (this code is working on server methods when client is called not outside there):
```csharp
            //get all clients and call interface methods
            foreach (var call in SignalGo.Server.Models.OperationContext.Current.GetAllClientCallbackList<ISignalGoClientMethods>())
            {
                //call GetMeSignalGo method
                var result = call.GetMeSignalGo("test");

                Console.WriteLine("GetMeSignalGo result: " + result.Item1);

                //call HelloSignalGo method
                call.HelloSignalGo("hello signalGo");

                Console.WriteLine("hello signalGo call Success");
            }
```

Note: if SignalGo.Server.Models.OperationContext.Current value were null that mean is you call this outside server methods when clients are called, if you want access to client inside of new thread or outside of service methods when client called you can create instance manualy like:

```csharp
SignalGo.Server.Models.OperationContext context = new SignalGo.Server.Models.OperationContext();
//server is your ServerProvider instance
context.ServerBase = server;
```

or:

```csharp
//server is your ServerProvider instance
var allClients = server.GetAllClientServices<ISignalGoClientMethods>();
```

there is to more methods to manage clients callbacks.read [OperationContext](https://github.com/SignalGo/SignalGo-full-net/wiki/OperationContext-and-Broadcasting-and-clients-managements-in-server-side)

# [C# sample source project](https://github.com/SignalGo/csharp-sample)