AsyncActions is signalGo class that help you run a method or somthing to another method:
```csharp
                AsyncActions.Run(() =>
                {
                    //your code
                }, (ex) =>
                {
                    //when your code have exception
                });
```