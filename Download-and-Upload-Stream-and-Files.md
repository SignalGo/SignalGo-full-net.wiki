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

## Step 2 : make your upload method in **Server Side**

### How to use upload stream from client?


1.make your service interface wrapper:
```csharp
    [ServiceContract("ProfileStorageManagerService", InstanceType.SingleInstance)]
    public interface IProfileStorageManager
    {
        MessageContract UploadProfileImage(string fileName, StreamInfo<string> streamInfo);
    }
```
2.your upload methods must have one StreamInfo paramter for read stream data.

3.you can make <T> generic for StreamInfo for send data from client to server or make it in parameters

4.implement your interface in server side and make your method and plan:

```csharp
public class ProfileStorageManager : IProfileStorageManager
    {
        public MessageContract UploadProfileImage(string fileName, StreamInfo<string> streamInfo)
        {
            //you can use OperationContext<T> to get your client setting with client id if you dont have client plan ignore it
            var currentUserSetting = OperationContext<YourSettingClass>.GetCurrent(streamInfo.ClientId);
            string filePath = "your file path to save";

            //this is an example to read stream and save to file
            using (var fileStream = new FileStream(filePath, FileMode.OpenOrCreate, FileAccess.ReadWrite, FileShare.ReadWrite))
            {
                var lengthWrite = 0;
                while (lengthWrite != streamInfo.Length)
                {
                    byte[] bytes = new byte[1024];
                    var readCount = streamInfo.Stream.Read(bytes, 0, bytes.Length);
                    if (readCount <= 0)
                        break;
                    fileStream.Write(bytes, 0, readCount);
                    lengthWrite += readCount;
                    //if you have a progress bar in client side this code will send your server position to client and client can position it if you don't have progressbar just pervent this line
                    streamInfo.SetPositionFlush(lengthWrite);
                }
            }

            //make your custom result
            return MessageContract.Success();
        }
    }
```

## Step 3 : register your stream service class in **Server Side**

```csharp
ServerProvider provider = new ServerProvider();
//another provider plan
provider.RegisterStreamService<ProfileStorageManager>();
//start your provider code
```