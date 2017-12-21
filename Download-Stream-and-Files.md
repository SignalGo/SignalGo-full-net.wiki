SignalGo supports streaming easy and faster than another protocol to send or receive files and streams.

### Why we should use signalGo streaming system?
SignalGo is using json to serialize and deserialize data and that is not supports streaming system and if you want send byte data to server or receive signalgo must convert it to json (to string or base64 string) and this will go to make large data to send or receive however this way make busy your methods calls from client to server or etc.

SignalGo streaming is instade of your client connection that make new tcp connection and not use json to send byte array and file that will send and receive direct bytes.

## Step 1 : make your download method in **Server Side**

### How to use download stream from client?

1.make your service interface wrapper:
```csharp
    [ServiceContract("ProfileStorageManagerService", InstanceType.SingleInstance)]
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
provider.RegisterStreamService<ProfileStorageManager>();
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