SignalGo supports streaming file(s) in an easy way and it's faster than other protocols to send or receive files and streams over the network

### Why should we use signalGo streaming system?
SignalGo uses json to serialize and deserialize data. As you know streaming is not supported natively and if you want to send byte[] data to/from server Signalgo should first convert it to json (tipically in form of base64 string), serialize and once data has been received it must be deserialized and converted back fron base64 to byte[]. This is a very slow pattern and lacks rapidly resources, leading easily to a "memory overflow" exception for large files. It's definitively inefficient. SignalGo has its own mechanism to permit to stream large files without these issues. 
SignalGo creates a new tcp connection inside the established connection and uses it to send or recevive stream data. It doesn't use json for bytes[] streaming!
Follow these easy step to set up your raw data exchanger with SignalGo!

## Step 1 : make your download method in **Server Side**

### How to use download stream from client?

1.make your service interface wrapper:
```csharp
    [ServiceContract("ProfileStorageManagerService", ServiceType.StreamService, InstanceType.SingleInstance)]
    public interface IProfileStorageManager
    {
        StreamInfo<DateTime> DownloadProfileImage(int userId, string fileName);
    }
```
2.your download methods must use StreamInfo for return value.

3.you can make <T> generic for StreamInfo for send result to client.

4.implement your interface in server side and make your method and plan:
```csharp
    public class ProfileStorageManager : IProfileStorageManager
    {
        public StreamInfo<DateTime> DownloadProfileImage(int userId, string fileName)
        {
            //do somthing
            var filePath = "your file path";
            var stream = new StreamInfo<DateTime>();
            if (!File.Exists(filePath))
            {
                //return error when want for example file not found
                stream.Status = System.Net.HttpStatusCode.NotFound;
                return stream;
            }

            var file = new System.IO.FileInfo(filePath);
            stream.Stream = file.Open(FileMode.Open, FileAccess.ReadWrite, FileShare.ReadWrite);
            //length is important
            stream.Length = file.Length;
            //your result data
            stream.Data = file.LastWriteTime;
            return stream;
        }
    }
```

5.SignalGo automatic dispose your stream after sent to client or client disconnected.

## Step 2 : register your stream service class in **Server Side**

```csharp
ServerProvider provider = new ServerProvider();
//another provider plan
provider.RegisterServerService<ProfileStorageManager>();
//start your provider code
```
## Step 3 : call and download in **Client Side**

1.Register your storage interface in client provider:
```csharp
CurrentProvider = new ClientProvider();
//connect to your server
CurrentProvider.Connect("your server address here");
//register your stream interface
var profileStorageManagerService = CurrentProvider.RegisterStreamServiceInterfaceWrapper<IProfileStorageManager>();

//use your service
using(var streamInfo = profileStorageManagerService.DownloadProfileImage(1234, "test file name"))
{
     //use your stream result
     if (streamInfo.Status == System.Net.HttpStatusCode.OK)
     {
          var bytes = new byte[1024];
          var readCount = streamInfo.Stream.Read(bytes, 0, bytes.Length);
          //another plan
     }
}
```