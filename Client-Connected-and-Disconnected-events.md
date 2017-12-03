```csharp
                //one client connected
                server.ConnectedClientAction = (client) =>
                {
                    client.OnDisconnected = () =>
                    {
                        //client disconnected
                    };
                };

                //or another way to detect client disconneced:
                server.DisconnectedClientAction = (client) =>
                {

                };
                //force disconnect client
                server.CloseClient(clientInfo);

                //server disconnected
                server.DisconnectedAction = () =>
                {

                };

```