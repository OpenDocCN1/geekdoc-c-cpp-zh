

```
// -- Event categories -
// Categories must be numbered consecutively starting at 1. //
//////////////////////////////////////////////////////////////

MessageId=0x1
Severity=Success
SymbolicName=INSTALL_CATEGORY
Language=English
Installation
.

MessageId=0x2
Severity=Success
SymbolicName=DATA_CATEGORY
Language=English
Database Query
.

MessageId=0x3
Severity=Success
SymbolicName=UPDATE_CATEGORY
Language=English
Data Update
.

MessageId=0x4
Severity=Success
SymbolicName=NETWORK_CATEGORY
Language=English
Network Communication
.

// -- Event messages -
//////////////////////////////////////////////////////////////

MessageId = 1000
Severity = Success
Facility = Application
SymbolicName = MSG_CONNECT_1000
Language=English
Connection successful.

MessageId = 1001
Severity = Error
Facility = Application
SymbolicName = MSG_CONNECT_FAILED_1001
Language=English
Could not connect to server %1.
.

MessageId = 1002
Severity = Error
Facility = Application
SymbolicName = MSG_DB_UPDATE_1002
Language=English
Database update failed.
.

MessageId = 1000
Severity = Success
Facility = Application
SymbolicName = APP_UPDATE
Language=English
Application=%5$002 updated.
.
; // -- Event log display name -
; // *********************************************************
MessageId = 5001
Severity = Success
Facility = Application
SymbolicName = EVENT_LOG_DISPLAY_NAME_MSGID
Language=English
Professional C# Sample Event Log
.
; // -- Language message parameters -
; // Language independent insertion strings
; // *********************************************************
MessageId = 5002
Severity = Success
Facility = Application
SymbolicName = EVENT_LOG_SERVICE_NAME_MSGID
Language=English
EventLogDemo.EXE
```

有关消息文件的精确语法，请查看 MSDN 文档中关于消息文本文件（http://msdn.microsoft.com/en-us/library/windows/desktop/dd996906(v=vs.85).aspx）的内容。

使用消息编译器 mc.exe 创建二进制消息文件。以下命令将包含消息的源文件编译为带有 .bin 扩展名的消息文件以及 Messages.rc 文件（该文件包含对二进制消息文件的引用）：

```
mc -s EventLogDemoMessages.mc
```

接下来，必须使用资源编译器 rc.exe。以下命令创建资源文件 EventLogDemoMessages.RES：

```
rc EventLogDemoMessages.rc
```

使用链接器，可以将二进制消息文件 EventLogDemoMessages.RES 绑定到本机 DLL：

```
link /DLL /SUBSYSTEM:WINDOWS /ENTRY:@MCINIT:86 EventLogDemoMessages.RES
```

现在，可以按照以下代码所示注册定义资源文件的事件源。首先，检查名为 EventLogDemoApp 的事件源是否存在。如果事件日志不存在且必须创建，则下一步检查将验证资源文件是否可用。MSDN 文档中的一些示例演示了将消息文件写入 <windows>\system32 目录，但你不应该这样做。将消息 DLL 复制到可以通过 SpecialFolder 枚举值 ProgramFiles 获取的特定于程序的目录。如果需要在多个应用程序之间共享消息文件，可以将其放入 Environment.SpecialFolder.CommonProgramFiles。

```
string logName = "ProcSharpLog";
string sourceName = "EventLogDemoApp";
string resourceFile = Environment.GetFolderPath(
    Environment.SpecialFolder.ProgramFiles) +
    @"\ProcSharp\EventLogDemoMessages.dll";

if (!EventLog.SourceExists(sourceName))
{
    if (!File.Exists(resourceFile))
    {
        Console.WriteLine("Message resource file does not exist");
        return;
    }

    var eventSource = new EventSourceCreationData(sourceName, logName);
    eventSource.CategoryResourceFile = resourceFile;
    eventSource.CategoryCount = 4;
    eventSource.MessageResourceFile = resourceFile;
    eventSource.ParameterResourceFile = resourceFile;

    EventLog.CreateEventSource(eventSource);
}
else
{
    logName = EventLog.LogNameFromSourceName(sourceName, ".");
}

var evLog = new EventLog(logName, ".", sourceName);
evLog.RegisterDisplayName(resourceFile, 5001);
```

> 注意 若要删除先前创建的事件源，可以使用 EventLog.DeleteEventSource(sourceName)。若要删除日志，可以调用 EventLog.Delete(logName)。

现在可以使用 WriteEvent 方法而非 WriteEntry 来写入事件日志条目。WriteEvent 要求 EventInstance 类型的对象作为参数。使用 EventInstance，可以分配消息 ID、类别以及 EventLogEntryType 类型的严重性。除了 EventInstance 参数外，WriteEvent 还接受用于带有参数的消息以及以字节数组形式的二进制数据的参数。

```
using (var log = new EventLog(logName, ".", sourceName))
{
    var info1 = new EventInstance(1000, 4,
        EventLogEntryType.Information);
log.WriteEvent(info);
var info = new EventInstance(1001, 4,
    EventLogEntryType.Error);
log.WriteEvent(info, "value1");
var info = new EventInstance(1002, 3,
    EventLogEntryType.Error);
byte[] additionalInfo = { 1, 2, 3 };
log.WriteEvent(info, additionalInfo);
}
```

**注意** 对于消息标识符，请定义带有 `const` 值的类，这些值为应用程序中的标识符提供更有意义的名称。

可以使用事件查看器读取事件日志条目。

## 性能监控

性能监控可用于获取有关应用程序正常行为的信息，将当前系统行为与先前建立的基准进行比较，并观察变化和趋势，尤其是在服务器上运行的应用程序中。当有越来越多的用户访问应用程序时，在第一个用户抱怨性能问题之前，系统管理员就可以采取行动，并在需要的地方增加资源。性能监视器 (PerfMon) 是查看所有性能计数器以便早期采取行动的绝佳工具。作为开发人员，此工具也大有助于理解正在运行的应用程序及其基础技术。

Microsoft Windows 拥有许多性能对象，例如 System、Memory、Objects、Process、Processor、Thread、Cache 等等。这些对象中的每一个都有许多可监视的计数器。例如，使用 Process 对象，可以监视所有进程或特定进程实例的用户时间、句柄计数、页错误、线程计数等等。.NET Framework 和多个应用程序（例如 SQL Server）也会添加特定于应用程序的对象。

### 性能监控类

System.Diagnostics 命名空间提供了以下用于性能监控的类：

- PerformanceCounter — 既可用于监视计数器，也可用于写入计数器。还可以使用此类创建新的性能类别。
- PerformanceCounterCategory — 使你能够遍历所有现有类别以及创建新类别。可以以编程方式获取类别中的所有计数器。
- PerformanceCounterInstaller — 用于安装性能计数器。其用法与先前讨论过的 EventLogInstaller 类似。

### 性能计数器生成器

示例应用程序 PerformanceCounterDemo 是一个仅带有两个按钮的简单 Windows 应用程序，用于演示写入性能计数器。一个按钮的处理程序注册性能计数器类别；另一个按钮的处理程序写入性能计数器值。与示例应用程序类似，可以将性能计数器添加到 Windows 服务（参见第 27 章“Windows 服务”）、网络应用程序（参见第 26 章“网络”）或任何其他你希望从中接收实时计数的应用程序中。

