

设备是每个即插即用驱动程序都必须包含回调的事件。驱动程序对象的 IDriverEntry::OnDeviceAdd 回调创建设备对象。

驱动程序实现的回调接口名称通常采用 IObjectAction 形式，其中 Object 标识接口适用的对象，Action 指示接口的功能。例如，IQueueCallbackRead 接口用于 I/O 队列，包含在队列接收到读取请求时调用的方法。

表 3.2 列出了驱动程序可能实现的回调接口。

## 表 3.2 驱动程序回调对象和接口

| 对象类型 | 回调接口 | 描述 |
| :--- | :--- | :--- |
| 基对象，或任何从基对象类型 Driver 继承的对象 | IObjectCleanup | 提供在删除对象之前所需的过程，通常是释放对对象持有的任何引用。 |
| | IDriverEntry | 提供主入口点和用于初始化驱动程序及添加其设备的方法。 |
| 设备 | IPnpCallback | 处理设备停止、移除和电源状态更改。 |
| | IPnpCallbackHardware | 提供设备通电前和断电后的硬件相关操作。 |
| | IPnpCallbackSelfManagedIo | 在特定即插即用和电源管理状态下，提供由驱动程序而非框架控制 I/O 操作的功能。 |
| | IFileCallbackCleanup | 处理特定设备上文件对象的清理请求。 |
| | IFileCallbackClose | 处理特定设备上文件对象的关闭请求。 |
| I/O 队列 | IQueueCallbackCreate | 处理文件创建请求。 |
| | IQueueCallbackDefaultIoHandler | 处理未由其他接口实现的创建、设备 I/O 控制、读取和写入请求。 |
| I/O 请求 | IQueueCallbackDeviceIoControl<br>IQueueCallbackIoResume<br>IQueueCallbackIoStop<br>IQueueCallbackRead<br>IQueueCallbackWrite<br>IImpersonateCallback<br>IRequestCallbackCancel<br>IRequestCallbackRequestCompletion | 处理设备 I/O 控制请求。<br>在其队列停止后，恢复处理 I/O 请求。<br>因为其队列正在停止，停止处理 I/O 请求。<br>处理读取请求。<br>处理写入请求。<br>为某些 Win32 I/O 操作提供模拟功能。<br>处理 I/O 请求的取消。<br>处理 I/O 请求的完成。 |

## 3.4 UMDF 驱动程序功能

UMDF 驱动程序可以调用框架中的方法，并可以使用 Win32 API 和其他 Windows 用户模式功能。

每个 UMDF 驱动程序必须执行以下操作：

- 支持 COM 所需的 DllGetClassObject 导出。
- 实现 IClassFactory 接口以创建驱动程序对象。
- 在驱动程序类上实现 IDriverEntry 接口。

UMDF 驱动程序实现为进程内 COM 服务器。COM 运行时环境要求 DLL 导出 DllGetClassObject，该导出必须返回 IClassFactory 接口，以便 UMDF 可以创建驱动程序回调对象。

IDriverEntry 接口包括用于初始化和反初始化驱动程序的方法，以及在设备添加到系统时执行其他所需任务的方法。当驱动程序加载或卸载，以及即插即用管理器枚举驱动程序的设备之一时，UMDF 会调用这些方法。每个 UMDF 驱动程序都必须在驱动程序类上实现 IDriverEntry 接口。

### 3.4.1 模拟

UMDF 驱动程序在 LocalService 安全上下文中运行。LocalService 上下文在本地计算机上具有最低安全权限，并在网络上呈现匿名凭据。

在必要时，UMDF 驱动程序可以模拟客户端进程来处理 I/O 请求，但不包括即插即用、电源或其他系统请求。在驱动程序安装时，INF 文件指定驱动程序可以使用的最大模拟级别。

当应用程序调用 CreateFile 函数时，它可以为驱动程序指定模拟级别。模拟级别确定驱动程序可以在应用程序进程上下文中执行的操作。如果应用程序指定的级别与 INF 提供的最小级别不同，反射器将使用两者中较低的级别。

驱动程序通过调用带有所需模拟级别和驱动程序 IImpersonationCallback 接口指针的 IWDFIoRequest::Impersonate 方法来请求模拟。IImpersonationCallback 接口包含一个方法 OnImpersonation，该方法应实现模拟期间必须运行的代码。为防止安全泄漏，OnImpersonation 应仅执行需要模拟的任务，不应调用任何其他框架方法。正确处理模拟是编写安全驱动程序的关键。

### 3.4.2 设备属性存储

设备属性存储是注册表中的一个区域，UMDF 驱动程序可以在其中维护有关其设备属性的信息。UMDF 驱动程序可以在初始化期间通过调用 IWDFDeviceInitialize::RetrieveDevicePropertyStore 方法来创建设备属性存储（或检索现有属性存储）。该方法返回指向 IWDFNamedPropertyStore 接口的指针，驱动程序可以通过该接口设置和获取设备属性的值。

属性存储的格式和内容由驱动程序定义。属性存储在注册表中持续存在，直到设备从系统卸载为止。

## 3.5 I/O 请求流

图 3.2 显示了 I/O 请求从应用程序到 UMDF 驱动程序所采取的路径。

![](img/9e6e9e36f563ac48315f3ea17a73b769_70_0.png)

图 3.2 到 UMDF 驱动程序的 I/O 流

调用方使用 Win32 API 向由 UMDF 驱动程序管理的设备发送 I/O 请求，就像对待任何其他设备一样。Win32 API 调用相应的内核模式 I/O 例程，Windows 内核 I/O 管理器创建 I/O 请求数据包 (IRP) 并将此 IRP 发送到目标设备的内核模式设备堆栈顶部的驱动程序。对于由 UMDF 驱动程序管理的设备，反射器是内核模式设备堆栈顶部的驱动程序。

反射器创建三种类型的设备对象：

- 上设备对象——位于设备的内核模式堆栈顶部，因此是来自 I/O 管理器的 IRP 的反射器目标。当 IRP 到达时，反射器使用进程间通信将其转发到运行框架和驱动程序的用户模式驱动程序主机进程。UMDF 拦截请求并调用驱动程序事件回调接口中的方法来处理它。反射器为其参与的每个设备堆栈创建一个上设备对象。

- 下设备对象——是源自用户模式驱动程序的 I/O 请求的反射器目标，因此是用户模式设备堆栈中底层驱动程序的默认 I/O 目标。用户模式驱动程序可能会发出 I/O 请求，以在其自身设备上执行设备 I/O 控制操作，或从另一设备检索数据以完成其自身的某个请求。反射器为其参与的每个堆栈创建一个下设备对象。

- 控制设备对象——管理与驱动程序管理器之间的 I/O 请求，这些请求不是发往驱动程序的正常 I/O 流的一部分。相反，控制设备对象在反射器和驱动程序管理器之间启用“旁带” I/O，该 I/O 独立于正常的 I/O、电源管理和即插即用请求流。反射器每个系统仅创建一个控制设备对象。

除了创建 IRP 以表示用户 I/O 请求之外，I/O 管理器还会发送 IRP 以通知驱动程序即插即用请求、电源管理请求、设备状态更改以及关于设备和驱动程序资源的查询（以及其他用途）。因此，UMDF I/O 模式涵盖 I/O 请求分发和即插即用

