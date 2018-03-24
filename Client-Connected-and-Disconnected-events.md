```csharp
                //one client connected
                server.OnConnectedClientAction = (client) =>
                {
                    client.OnDisconnected = () =>
                    {
                        //client disconnected
                    };
                };

                //or another way to detect client disconneced:
                server.OnDisconnectedClientAction= (client) =>
                {

                };
                //force disconnect client
                server.CloseClient(clientInfo);

                //server disconnected
                server.DisconnectedAction = () =>
                {

                };

```