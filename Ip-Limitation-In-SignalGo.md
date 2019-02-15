You can do limit clients IP addresses from your server side services.just use ClientLimitation attributes over your methods that you want limit it

Fallow examples:

in this example every clients those has ("123.123.162.169" , "321.528.123.144") ips they can call your "RemoveTagInfo" method:
```csharp
        [SignalGo.Server.DataTypes.ClientLimitation(AllowAccessList = new string[] { "123.123.162.169" , "321.528.123.144" })]
        public MessageContract RemoveTagInfo(int tagId)
        {
            //logic code exmaple
            return null;
        }
```

in this example every clients those has "2.2.162.169" ip they cannot call your "RemoveTagInfo" method:
```csharp
        [SignalGo.Server.DataTypes.ClientLimitation(DenyAccessList = new string[] { "2.2.162.169" })]
        public MessageContract RemoveTagInfo(int tagId)
        {
            //logic code exmaple
            return null;
        }
```


you can customize signalgo ip limitation in real time too, fallow this example:

```csharp
    public class MyClientLimitationAttribute : SignalGo.Server.DataTypes.ClientLimitationAttribute
    {
        /// <summary>
        /// return every client you want allow them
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