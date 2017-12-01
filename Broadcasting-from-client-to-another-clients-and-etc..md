SignalGo have easy way with best architecture for broadcast messages from client to another clients or server to another clients but for both ways you need server to manage broadcasting system. Clients don't have access to another clients this is security level reason of signalGo so server must manage broadcasting system for clients.

If you read [Server Provider Examples](https://github.com/SignalGo/SignalGo-full-net/wiki/Service-Providers-%28Server-Side-Example%29) you can easy create broadcasting class and service, because this is reverse service level creation. for example in your server services your first created interface and next you created class in server side that implemented service interface and client just need that interface to call methods.

In broadcast service you create interface service and create class in client side that implemented service interface and server just need that interface to call client methods.

C# examples (shared interface service):

