SignalGo is using json for default serialize and desrialize data structure, json.net cannot serialize and deserialize all of objects like System.Drawing.Bitmap or etc.

SignalGo have 2 Actions for client and server you can use and you learn SignalGo to "How serialize and deserialize my objects".

for example if you have a model like this:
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

you dont need toch your model or change your types inside of your model.
you need just fill two actions in signalGo:
```csharp
                SerializeHelper.HandleSerializingObject<Bitmap, byte[]>((obj) =>
                {
                    using (var stream = new MemoryStream())
                    {
                        obj.Save(stream, System.Drawing.Imaging.ImageFormat.Bmp);
                        return stream.ToArray();
                    }
                });

                SerializeHelper.HandleDeserializingObject<byte[], Bitmap>((obj) =>
                {
                    using (var stream = new MemoryStream(obj))
                    {
                        return new Bitmap(stream);
                    }
                });
```

### SignalGo.Shared.Helpers.SerializeHelper.HandleSerializingObject :

this action get two generic template from you to handle your object serialize and desrialization.First generic is your model to serialize and second generic is your result for return to provider,for example you can convert Bitmap to byte array or base64 string or etc.

for example for base64 string:

```csharp
                SerializeHelper.HandleSerializingObject<Bitmap, string>((obj) =>
                {
                    using (var stream = new MemoryStream())
                    {
                        obj.Save(stream, System.Drawing.Imaging.ImageFormat.Bmp);
                        var bytes = stream.ToArray();
                        string base64String = Convert.ToBase64String(bytes, 0, bytes.Length);
                        return base64String;
                    }
                });
```

### SignalGo.Shared.Helpers.SerializeHelper.HandleDeserializingObject :
this action is reverse of HandleSerializingObject.First generic is your model to deserialize and second generic is your result for your method result,for example you can convert byte array or base64 string to Bitmap or etc.

for example for base64 string:

```csharp
                SerializeHelper.HandleDeserializingObject<string, Bitmap>((obj) =>
                {
                    var bytes = Convert.FromBase64String(obj);
                    using (var stream = new MemoryStream(bytes))
                    {
                        return new Bitmap(stream);
                    }
                });
```