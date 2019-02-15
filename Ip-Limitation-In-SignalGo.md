You can limit client IP addresses server side. Just use ClientLimitation attribute on methods you want to limit
Examples:
in this example clients with addresses "123.123.162.169" and "321.528.123.144" are authorized to call your "RemoveTagInfo" method:
```csharp
        [SignalGo.Server.DataTypes.ClientLimitation(AllowAccessList = new string[] { "123.123.162.169" , "321.528.123.144" })]
        public MessageContract RemoveTagInfo(int tagId)
        {
            //logic code exmaple
            return null;
        }
```

in this example the client with "2.2.162.169" ip address is not authorized to call "RemoveTagInfo" method:
```csharp
        [SignalGo.Server.DataTypes.ClientLimitation(DenyAccessList = new string[] { "2.2.162.169" })]
        public MessageContract RemoveTagInfo(int tagId)
        {
            //logic code exmaple
            return null;
        }
```


You can do also real time customization of SignalGo Ip limitation feature like in this example:

```csharp
    public class MyClientLimitationAttribute : SignalGo.Server.DataTypes.ClientLimitationAttribute
    {
        /// <summary>
        /// returns clients you want authorize
        /// </summary>
        /// <returns></returns>
        public override string[] GetAllowAccessIpAddresses()
        {
            //return code to allow ip addresses
        }

        /// <summary>
        /// return every client you don't want allow them
        /// </summary>
        /// <returns></returns>
        public override string[] GetDenyAccessIpAddresses()
        {
            //return code to deny ip addresses
        }
    }
```

for use it just use MyClientLimitationAttribute over your methods. 