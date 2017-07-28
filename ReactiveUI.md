### 1. Действия с дипазонами. При попытке добавления элементов в коллекцию при помощи AddRange(), появляется ошибка.
```cs
CmdUpdateLogs = ReactiveCommand.CreateFromTask<long, List<Log>>(async _ => await UpdateLogs());
CmdUpdateLogs.ObserveOn(RxApp.MainThreadScheduler).Subscribe(ll => Logs.InsertRange(0, ll));
```
> An unhandled exception of type 'System.NotSupportedException' occurred in System.Reactive.Core.dll
> Additional information: Действия с диапазоном не поддерживаются.
## FIX:
```cs
RxApp.SupportsRangeNotifications = false;`
```