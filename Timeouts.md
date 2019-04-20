# Timeouts Server side
To set timeouts server side you must specify them when you instantiate your server provider:

`//create your server provider`
`serverProvider = new ServerProvider();`
                    
`serverProvider.ProviderSetting.ReceiveDataTimeout = new TimeSpan(1, 0, 0);`
`serverProvider.ProviderSetting.SendDataTimeout = new TimeSpan(1, 0, 0);`

# Timeouts Client side
To set timeouts clientside you must specify them when you instantiate your client provider:

`//create your clientprovider`
`ClientProvider Client { get; set; } = new ClientProvider();
                    
`Client .ProviderSetting.ReceiveDataTimeout = new TimeSpan(1, 0, 0);`
`Client .ProviderSetting.SendDataTimeout = new TimeSpan(1, 0, 0);`
