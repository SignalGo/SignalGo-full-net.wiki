SignalGo supports streaming easy and faster than another protocol to send or receive files and streams.

### Why we should use signalGo streaming system?
SignalGo is using json to serialize and deserialize data and that is not supports streaming system and if you want send byte data to server or receive signalgo must convert it to json (to string or base64 string) and this will go to make large data to send or receive however this way make busy your methods calls from client to server or etc.

SignalGo streaming is instade of your client connection that make new tcp connection and not use json to send byte array and file that will send and receive direct bytes.

## Step 1 : make your upload method in **Server Side**

### How to use upload stream from client?


1.make your service interface wrapper:
```csharp
    [ServiceContract("ProfileStorageManagerService", ServiceType.StreamService, InstanceType.SingleInstance)]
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

## Step 2 : register your stream service class in **Server Side**

```csharp
ServerProvider provider = new ServerProvider();
//another provider plan
provider.RegisterServerService<ProfileStorageManager>();
//start your provider code
```


## Step 3 : call and upload in Client Side

```csharp
            CurrentProvider = new ClientProvider();
            //connect to your server
            CurrentProvider.Connect("your server address to connect");

            var profileStorageManagerService = CurrentProvider.RegisterStreamServiceInterfaceWrapper<IProfileStorageManager>();

                    using (var stream = new File.Open("your file address on disk",FileMode.Open, FileAccess.Write, FileShare.None))
                    {
                        //automatic upload sample
                        var uploadResult = profileStorageManagerService.UploadProfileImage("profileimage.png", new SignalGo.Shared.Models.StreamInfo<string>() { Length = stream.Length, Stream = stream });
                        
                        //manual upload sample
                        var streamInfo = new SignalGo.Shared.Models.StreamInfo<string>() { Data = "profileimage.png", Length = stream.Length, Stream = stream};
                        //when your connection is ready this action call and you can write your stream
                        streamInfo.WriteManually = (writeStream) =>
                        {
                            long length = stream.Length;
                            long position = 0;
                            int blockOfRead = 1024;
                            while (length != position)
                            {
                                if (position + blockOfRead > length)
                                    blockOfRead = (int)(length - position);
                                var bytes = new byte[blockOfRead];
                                var readCount = stream.Read(bytes, 0, bytes.Length);
                                position += readCount;
                                writeStream.Write(bytes, 0, readCount);
                                //if you are using SetPositionFlush in server side use this line else ignore
                                var serverPosition = streamInfo.GetPositionFlush();
                            }
                        };
                        var uploadResult = profileStorageManagerService.UploadProfileImage("profileimage.png", streamInfo);
                        //your custom result
                        isUpload = uploadResult.IsSuccess;
                    }
```