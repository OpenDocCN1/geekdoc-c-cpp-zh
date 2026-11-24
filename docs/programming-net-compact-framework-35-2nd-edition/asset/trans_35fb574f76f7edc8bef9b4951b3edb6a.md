

此函数调用的接收者是一个名为 StartupCallback 的函数，它是我们 FindPrograms 示例中 MainForm 类的成员。然而，我们不能像在非托管 C 中那样直接传递函数指针。相反，我们传递 .NET 的等价物，即 EventHandler 类型的委托。以下是委托的声明，以及支持启动线程所需的其他声明：

```
// Startup thread definitions
StartupThread thirdStartup = null;
private EventHandler deleStartup;
private bool bRapiConnected = false;
```

我们按如下方式初始化委托：

```
deleStartup = new EventHandler(this.StartupCallback);
```

然后将其传递给我们启动线程包装器对象的构造函数：

```
// Create thread to connect to RAPI.
thirdStartup = new StartupThread(this, deleStartup);
if (thirdStartup.Run())
    thirdStartup = null;
```

创建 StartupThread 对象后，我们调用 Run 成员来启动它。这种两步方法——先创建对象，再初始化对象——可能对来自其他面向对象 API 的 C++ 程序员来说很熟悉。两步方法之所以有效，是因为构造函数不易提供返回值，且在失败时也无法报告失败原因。独立的初始化函数——本示例中的 Run——可以同时完成这两项工作。

我们的跨线程委托函数 StartupCallback 接受两个参数：sender 和 e。参数名称暗示它们可能有用，但每个名称所暗示的内容与每个参数实际包含的内容并不完全一致。第一个参数 sender 标识函数调用的接收者——即正在接收 Invoke 调用的控件——而非名称所暗示的发送方。第二个参数 e 的类型为 EventArgs。由于第一个参数没有提供任何有用信息，你可能会认为第二个参数——似乎旨在包含事件参数——能提供一两个有用的提示。虽然 EventArgs 是所有其他事件参数类的基类，但此类型不包含任何事件数据。那么，这把我们带到了哪里？就是两个基本为空的参数。

由于两个参数都无用，我们构建代码，使该函数只有一个可能的调用者，即线程包装器对象 thr-Scheduler。调用的接收者随后访问该调用者的公共数据，以获取跨线程函数调用所需的任何参数并相应地做出响应。由于 Invoke 方法的工作方式，在主线程运行 Invoke 目标函数时，我们的后台线程会被阻塞。这样一来，我们的代码就是线程安全的。

清单 9.3 展示了 StartupCallback 函数的代码，该函数借助 Control 类中的 Invoke 方法接收跨线程调用。

### 清单 9.3：StartupCallback 接收来自启动线程的 Invoke 调用

```
private void
StartupCallback(object sender, System.EventArgs e)
{
    INVOKE_STARTUP it = this.m_thrdStartup.itReason;
    switch(it)
    {
        case INVOKE_STARTUP.STARTUP_SUCCESS:
            m_bRapiConnected = true;
            EnableUI();
            break;
        case INVOKE_STARTUP.STARTUP_FAILED:
            ResetUI();
            break;
        case INVOKE_STARTUP.STATUS_MESSAGE:
            sbarMain.Text = m_thrdStartup.strBuffer;
            break;
    }
}
```

连接主线程与启动线程的关键元素是连接状态标志 m_bRapiConnected。当启动线程建立 RAPI 连接时，它会向主线程发送 STARTUP_SUCCESS 代码，主线程将连接标志设置为 true：

```
m_bRapiConnected = true;
```

此标志提醒我们在适当的时候关闭 RAPI 连接。例如，如清单 9.4 所示，当主窗体关闭时，我们也会关闭任何正在运行的工作线程。

### 清单 9.4：后台线程和 RAPI 连接的清理

```
private void
MainForm_Closed(object sender, System.EventArgs e)
{
    // If threads are running, trigger shutdown.
    // (this.m_thrdStartup != null)
    this.m_thrdStartup.bThreadContinue = false;
    if (this.m_thrdFindFiles != null)
    this.m_thrdFindFiles.bThreadContinue = false;
    if (m_bRapiConnected)
    {
    Rapi.CeRapiUninit();
    m_bRapiConnected = false;
    }
}
```

### 9.1.3.4 防御式编码

RAPI 是一种通信协议，这意味着你必须采用防御式编码。建立连接后，你的程序必须能够处理耗时较长的操作——读取或写入数据——这些操作可能需要很长时间，因为连接速度慢（USB 或串行），或者数据量大，或者两者兼有。此外，在两台机器之间通信时，连接可能会中断。例如，当用户将设备从其连接座中移除时，ActiveSync 会中断。除了连接中断之外，你的代码还必须处理没有可用连接（即没有设备）的可能性。

耗时较长的操作可能由阻塞函数、慢速连接，或者仅仅是需要移动大量数据引起。阻塞函数仅在请求的操作完成后才返回。例如，CeRapiInit 函数仅在建立 RAPI 连接后才返回，当没有设备存在时，该函数会挂起。事实上，大多数 RAPI 函数都是阻塞（也称为同步）的，并在返回前完成其工作。返回大量数据的函数可能需要几秒钟甚至几分钟才能完成。

虽然解决这些问题需要一些努力，但都不是完全无法克服的。为了避免程序的用户界面挂起，请使用后台线程。如果没有线程，应用程序可能会对用户的输入无响应，并可能让用户担心程序已挂起。线程——以及带有进度信息的用户反馈——有助于缓解此类用户担忧。

最后的挑战，即连接断开，可能稍微难以解决一些。对于单个函数调用，你必须警惕地检查返回值。此外，你会想要使用异常处理（try 和 catch 关键字），以便当代码深处出现故障时，你可以通过抛出异常来逃脱问题，并在调用栈更高层级恢复故障。异常处理简化了意外故障的处理。

## 9.2 访问对象存储

大多数 RAPI 函数涉及从对象存储读取或写入对象存储。如第 5 章“存储”中详细介绍，对象存储是基于 RAM 的存储区域，包含三个部分：文件系统、注册表和属性数据库。

Windows CE 文件系统与桌面文件系统非常相似。两者都是层次结构，支持嵌套子目录（有时称为文件夹）和最长可达 260 个字符的长文件路径。对象存储中的文件系统为 Windows CE 设备提供主要存储区域。可以添加称为可安装文件系统的其他文件系统，以扩展可用存储空间。两种常见的可安装文件系统是 Compact Flash 存储卡和 Secure Digital (SD) 存储卡。两者有时被称为存储卡，因为它们包含非易失性闪存，但两者都用于文件存储，而非用作程序内存。你可以使用 RAPI 函数访问对象存储文件以及可安装文件系统文件。

注册表提供了一个用于存储应用程序和系统设置的层次结构。注册表对 Windows CE 与对桌面 Windows 同样重要。注册表包含操作系统用于各种任务的设置；示例包括在系统启动时加载的设备驱动程序和要启动的应用程序。使用 RAPI 函数，你可以访问连接的 Windows CE 设备注册表的任何部分。

对象存储的第三部分，属性数据库，提供了一种内存高效的方式来存储和访问稀疏填充的记录信息。这些数据库由内置 PDA 应用程序——日历、收件箱、任务列表和联系人列表——用于各自的存储需求。一般来说，属性数据库提供了一种存储小型、相对静态数据的简便方法。当记录数超过 1,000 条或更改数增加时，CE 属性数据库的性能会下降。SQL Server CE 数据库满足

