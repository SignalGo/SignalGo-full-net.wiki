If you host signalgo services in IIS, it will automatically handles https from iis and you don't need change anythings, but if you want use ssl in pure signalgo (console server application) try this example:

```csharp
//open you Certificate file path
System.Security.Cryptography.X509Certificates.X509Certificate2 ca1 = new System.Security.Cryptography.X509Certificates.X509Certificate2(fileName);
//set your server provider as https (provider is instance of ServerProvider)
provider.ProviderSetting.HttpSetting.IsHttps = true;
//set your Certificate to serverprobider setting
provider.ProviderSetting.HttpSetting.X509Certificate = ca1;
```