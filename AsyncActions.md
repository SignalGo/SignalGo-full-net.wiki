AsyncActions is a SignalGo class that helps you tu run a method into another thread. This is the typical usage:

```csharp
                AsyncActions.Run(() =>
                {
                    //your code
                }, (ex) =>
                {
                    //when your code have exception
                });
```
Please note that code will run in another thread! Be carefull when refreshing UI controls!! Use BeginInvoke/EndInvoke patterns for UI controls!

AsyncActions IS NOT awaitable. So your code runs in parallel with other code. 