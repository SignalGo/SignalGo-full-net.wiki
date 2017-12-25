In this tutorial we will learn how to use SignalGo to create easily a server-client basic infrastructure.
It's for C# developers but users can easily translate code in others .NET supported languages as VB.NET for example.
Both client and server have an UI (windows forms) user can interact with (usually server runs as Console app or in a windows service). There's absolutely no difficult to switch to WPF UI, Windows Service or Console App instead of Windows Forms: the purpose of this tutorial is to teach how to set up and run a SignalGo infrastructure so user can use best suitable technology he needs.

# STEP 1: what we want to build
We will create a server-client infrastructure who can perform these simple basic tasks for example:
1. User can manually start server on Server UI clicking a button "Start server"
2. User can connect to server by clicking a button "Connect" on client UI
3. Client calls some methods on Server receiving results.
4. Server calls a method on a specific client receiving results.
5. User kills from Server one (or more clients) by clicking "Kill client" button

# STEP 2: create the solution
In Visual Studio create a new Solution with **2 Windows Forms projects** (one for client and one for server) and **1 Shared project** (needed for a bunch of necessary interfaces)

Solution **ServerClientSignalGo**:
1. ServerSignalGo (Windows Forms App) 
2. ClientSignalGo (Windows Forms App)
3. SharedSignalGo (Shared Project)

# STEP 3: install the SignalGo packages from NuGet
Projects in solution need to be added the appropriate SignalGo NuGet packages. Right click on the project and select "manage NuGet packages" to open the UI package manager where you can search the package to install.

For **ServerSignalGo** project search and install:
* SignalGo.Net.Server
* SignalGo.Net.Shared

For **ClientSignalGo** project search and install:
* SignalGo.Net.Client
* SignalGo.Net.Shared

For **SharedSignalGo** project:
* No SignalGo NuGet package needed

# STEP 4: prepare UI for ServerSignalGo
Add 3 buttons (**start server**, **kill ckients** and **ask client's machine name**) and a richtextbox (to **log events and results**) on the Form.

# STEP 5: prepare UI for ClientSignalGo
Add 2 buttons (**connect to server**, **get list of persons**), a richtextbox (to **log events and results**) on the Form and a datagridview (to show a list of complex object, in this case a list of Person.

# STEP 6: write classes and Interfaces into the **SharedSignalGo** project
This is the magic of SignalGo, we will go deep into the mechanism in a separate document. Now, for example, we want to perform these tasks:
- client must call a method on server that returns to client this message  "Hello from Server to client =>**[Your client's machine name]**"
- before returning the message to client, server must ask to client it's machine name to get proper **[Your client's machine name]**, assemble the message and then return it to the client
- client then call a method on server that returns to client a list<Person>  

## 6.1 Add the Person class to SharedSignalGo

We need it to return List<Person> or to other project accessible to both server and client)
```csharp
    public class Person
    {
        public string Name { get; set; }
        public string Surname { get; set; }
        public string Address { get; set; }
        public int Age { get; set; }
        public System.Drawing.Bitmap Picture { get; set; }
    }
``` 



