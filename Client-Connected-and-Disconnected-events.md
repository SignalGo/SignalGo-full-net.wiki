```csharp
                //one client connected
                server.OnClientConnectedAction = (client) =>
                {
                    client.OnDisconnected = () =>
                    {
                        //client disconnected
                    };
                };

                //or another way to detect client disconneced:
                server.OnClientDisconnectedAction = (client) =>
                {

                };
                //force disconnect client
                server.CloseClient(clientInfo);

                //server disconnected
                server.DisconnectedAction = () =>
                {

                };

```