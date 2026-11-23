

## 清单 9-5: 在 Service 上实现绑定

```
private final IBinder binder = new MyBinder();
//@Override
public IBinder onBind(Intent intent) {
    return binder;
}

public class MyBinder extends Binder {
    MyService getService() {
        return MyService.this;
    }
}
```

Service 与 Activity 之间的连接由 ServiceConnection 表示。你需要实现一个新的 ServiceConnection，重写 onServiceConnected 和 onServiceDisconnected 方法，以便在建立连接后获取 Service 实例的引用，如清单 9-6 所示。

## 清单 9-6: 绑定到 Service

```
// Reference to the service
private MyService serviceBinder;

// Handles the connection between the service and activity
private ServiceConnection mConnection = new ServiceConnection() {
    public void onServiceConnected(ComponentName className, IBinder service) {
        // Called when the connection is made.
        serviceBinder = ((MyService.MyBinder)service).getService();
    }

    public void onServiceDisconnected(ComponentName className) {
        // Received when the service unexpectedly disconnects.
        serviceBinder = null;
    }
}
```

要执行绑定，请调用 bindService，传入一个 Intent（显式或隐式）来选择要绑定的 Service，以及你新 ServiceConnection 实现的实例，如清单 9-6 的扩展所示：

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // Bind to the service
    Intent bindIntent = new Intent(MyActivity.this, MyService.class);
    bindService(bindIntent, mConnection, Context.BIND_AUTO_CREATE);
}
```

Service 绑定后，其所有公共方法和属性均可通过从 onServiceConnected 处理程序获得的 serviceBinder 对象访问。

Android 应用程序通常不共享内存，但在某些情况下，你的应用程序可能希望与（并绑定到）在不同应用程序进程中运行的 Service 进行交互。

你可以使用广播 Intent 或通过启动 Service 时使用的 Intent 中的 extras Bundle，以不同的方式与 Service 进行通信。如果你需要更紧密耦合的连接，可以使用 AIDL 使 Service 在应用程序边界之间可供绑定。AIDL 以操作系统级原语的形式定义 Service 的接口，允许 Android 在进程边界之间传输对象。AIDL 定义在第 15 章中介绍。

## 优先级后台服务

如你在第 3 章中所学，Android 采用动态方法来管理资源，这可能导致你的应用程序、Activity 和 Service 在几乎没有或没有警告的情况下被运行时终止。

在计算应当终止哪些应用程序和应用程序组件时，Android 为运行中的 Service 分配第二高优先级。只有活动的前台 Activity 在系统资源方面被视为更高优先级。

在极端情况下，如果你的 Service 正在直接与用户交互，则可能适当将其优先级提升到相当于前台 Activity 的级别。你可以通过使用 startForeground 方法将 Service 设置为在前台运行来实现这一点。

预期在前台运行的 Service 将直接与用户交互（例如，通过播放音乐）。因此，用户应始终意识到前台 Service 的存在。为确保这一点，对 startForeground 的调用必须指定一个正在进行的 Notification（本章后面将详细介绍），如清单 9-7 所示。只要 Service 在前台运行，此通知将至少持续那么长时间。

> 通过将 Service 移至前台，你实际上使运行时无法终止它以释放资源。同时运行多个无法终止的 Service 会使系统在资源耗尽的情况下极难恢复。
>
> 仅在 Service 正常运行所必需时才使用此技术，并且即使如此，也只在绝对必要的时间内保持 Service 在前台。

## 清单 9-7: 将 Service 移至前台

```
int NOTIFICATION_ID = 1;

Intent intent = new Intent(this, MyActivity.class);
PendingIntent pi = PendingIntent.getActivity(this, 1, intent, 0);

Notification notification = new Notification(R.drawable.icon,
        "Running in the Foreground", System.currentTimeMillis());
notification.setLatestEventInfo(this, "Title", "Text", pi);

notification.flags = notification.flags |
        Notification.FLAG_ONGOING_EVENT;

startForeground(NOTIFICATION_ID, notification);
```

清单 9-7 使用 setLatestEventInfo 使用默认状态窗口布局更新通知。本章后面你将学习如何为你的 Notification 指定自定布局。使用此技术，你可以向用户提供有关正在进行的 Service 的更多详细信息。

当你的 Service 不再需要前台优先级时，你可以将其移回后台，并可选地使用 stopForeground 方法删除正在进行的通知，如清单 9-8 所示。如果你的 Service 停止或被终止，通知将自动取消。

## 清单 9-8: 将 Service 移回后台

```
// Move to the background and remove the Notification
stopForeground(true);
```

> 在 Android 2.0 之前，可以使用 setForeground 方法将 Service 设置为前台。该方法现已弃用，将导致 no-op，实际上什么也不做。

## 使用后台线程

为确保你的应用程序保持响应，最佳做法是将所有缓慢、耗时的操作从主应用程序线程移至子线程。

> 所有 Android 应用程序组件——包括 Activity、Service 和 Broadcast Receiver——都在主应用程序线程上启动。因此，任何组件中的耗时处理都会阻塞所有其他组件，包括 Service 和可见的 Activity。

Android 提供两种后台处理替代方案。AsyncTask 类允许你定义要在后台执行的操作，然后提供事件处理程序，你可以使用它们来监控进度并在 GUI 线程上发布结果。

或者，你可以实现自己的 Thread 并使用 Handler 类在更新 UI 之前与 GUI 线程同步。本节将介绍这两种技术。

使用后台线程对于避免第 2 章中描述的“强制关闭”对话框至关重要。在 Android 中，如果 Activity 在五秒内未响应输入事件（例如按键），或者 Broadcast Receiver 在 10 秒内未完成其 onReceive 处理程序，则被视为无响应。

你不仅希望避免这种情况，甚至不想接近它。对所有耗时处理（包括文件操作、网络查找、数据库事务和复杂计算）都使用后台线程。

## 使用 AsyncTask 运行异步任务

AsyncTask 类提供了一种简单、方便的机制，将耗时操作移至后台线程。它提供了与 GUI 线程同步的事件处理程序的便利性，让你在任务完成时更新 Views 和其他 UI 元素以报告进度或发布结果。

AsyncTask 处理所有线程创建、管理和同步，使你能够创建一个异步任务，该任务包括在后台执行的处理以及在处理完成时执行的 UI 更新。

## 创建新的异步任务

要创建新的异步任务，你需要扩展 AsyncTask，如清单 9-9 的骨架代码所示。你的实现应指定 execute 方法中使用的输入参数类、进度报告值和结果值，格式如下：

```
AsyncTask<[Input Parameter Type], [Progress Report Type], [Result Type]>
```

如果你不需要或不想获取输入参数、更新进度或报告最终结果，只需为所需的任何或所有类型指定 void 即可。

## 清单 9-9: 使用字符串参数和整数进度及结果值的 AsyncTask 骨架实现

```
private class MyAsyncTask extends AsyncTask<String, Integer, Integer> {
    @Override
    protected void onProgressUpdate(Integer... progress) {
        // [...] Update progress bar, Notification, or other UI element ...
    }

    @Override
    protected void onPostExecute(Integer... result) {
        // [...] Report results via UI update, Dialog, or notification ...
    }
}

@Override
protected Integer doInBackground(String... parameter) {
    int myProgress = 0;
```

