SignalGo is an open-source and cross-platform project that helps you to easily create client-server infrastructure in a clear and concise way. 

![client and server](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c9/Client-server-model.svg/1200px-Client-server-model.svg.png)

You can send and receive any data from clients to server and from server to clients over local network or internet. SignalGo uses Tcp and Sockets to send and receive real-time functions or methods,

# What is the difference between SignalGo and Http Requests?

Http uses TCP but when client connects to server, it just sends header and get response. Then closes connection. It cannot again send headers once got response and get response again. Http is not a duplex data transfer mechanism. It's a very obsolete protocol for data exchange.

SignalGo is different: you can always send and receive data without disconnecting from server.

# What programming languages are supported by SignalGo?

This project was started in .NET framework, it's written completely in C# programming language, but for SignalGo client are supported both [Java](https://github.com/SignalGo/client-java) and [JavaScript](https://github.com/SignalGo/client-js).

Server and client are available in C#. For  Java and JavaScript only Client is available for now.

# What are the supported versions of .NET?
* .net35, .net4, .net45+
* .net standard 1.6+
* .net core app 1.1+
* .net portable