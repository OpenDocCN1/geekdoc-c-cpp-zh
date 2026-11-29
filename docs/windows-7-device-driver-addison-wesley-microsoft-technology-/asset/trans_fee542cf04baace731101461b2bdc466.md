

## 3.2 UMDF 模型概述

A UMDF driver runs in a driver host process that also hosts UMDF and a run-time environment. Each such driver operates as part of a stack of drivers that manage a device. The User Mode Drivers are loaded above the Kernel Mode Drivers at the top of the stack. Because user mode components do not have access to the system address space where the system and Kernel Mode Drivers maintain I/O requests and other shared data, the UMDF architecture includes components that communicate between kernel mode and user mode. Figure 3.1 shows the overall architecture of the UMDF driver model.

UMDF 驱动程序在驱动程序主机进程中运行，该进程还托管 UMDF 和运行时环境。每个此类驱动程序作为管理设备的驱动程序堆栈的一部分运行。用户模式驱动程序加载在堆栈顶部的内核模式驱动程序之上。因为用户模式组件无法访问系统和内核模式驱动程序在其中维护 I/O 请求和其他共享数据的系统地址空间，UMDF 架构包括用于在内核模式和用户模式之间通信的组件。图 3.1 显示了 UMDF 驱动程序模型的总体架构。

![](img/9e6e9e36f563ac48315f3ea17a73b769_62_0.png)

图 3.1 UMDF 驱动程序架构

Figure 3.1 shows two device stacks that service two different devices. Each device stack includes a UMDF driver that runs in its own driver host process. The figure includes the following components, described according to the typical flow of an I/O request.

图 3.1 显示了服务于两个不同设备的两个设备堆栈。每个设备堆栈包括在其自身驱动程序主机进程中运行的 UMDF 驱动程序。该图包含以下组件，按典型 I/O 请求流程进行描述。

- **Applications.** The applications are clients of the drivers. These applications are user mode processes that issue I/O requests through the Win32 File I/O API. The Win32 functions call I/O routines in the Windows kernel.

- **应用程序。** 应用程序是驱动程序的客户端。这些应用程序是用户模式进程，通过 Win32 文件 I/O API 发出 I/O 请求。Win32 函数调用 Windows 内核中的 I/O 例程。

- **Windows kernel.** The Windows kernel creates I/O request packets (IRPs) to represent the user mode I/O requests and forwards them to the top of the Kernel Mode Driver stack for the target device.

- **Windows 内核。** Windows 内核创建 I/O 请求数据包 (IRP) 来表示用户模式 I/O 请求，并将其转发到目标设备的内核模式驱动程序堆栈顶部。

- **Reflector.** The reflector is a Kernel Mode WDM Filter Driver that is installed at the top of the kernel mode device stack for each device that a UMDF driver manages. The reflector manages communication between the kernel mode components and the User Mode Driver host process. The reflector forwards I/O, power, and Plug and Play messages from the operating system to the driver host process, so that User Mode Drivers can respond to I/O requests and participate in Plug and Play device installation, enumeration, and management. The reflector also monitors the driver host process to ensure that it responds properly to messages and completes critical operations in a timely manner, thus helping to prevent driver and application hangs. Microsoft provides the reflector.

- **反射器。** 反射器是一种内核模式 WDM 筛选器驱动程序，安装在 UMDF 驱动程序管理的每个设备的内核模式设备堆栈顶部。反射器管理内核模式组件与用户模式驱动程序主机进程之间的通信。反射器将操作系统的 I/O、电源和即插即用消息转发到驱动程序主机进程，以便用户模式驱动程序可以响应 I/O 请求并参与即插即用设备安装、枚举和管理。反射器还监视驱动程序主机进程，以确保其正确响应消息并及时完成关键操作，从而帮助防止驱动程序和应用程序挂起。Microsoft 提供反射器。

- **Driver manager.** The driver manager creates and shuts down the driver host processes and maintains status information about them. It also responds to messages from the reflector. The driver manager runs as a Windows service and is started during installation of the first device that has a UMDF driver. One instance of the driver manager handles all of the driver host processes. The driver manager must be running all of the time that any device controlled by a UMDF driver is installed on the system. Microsoft provides the driver manager.

- **驱动程序管理器。** 驱动程序管理器创建和关闭驱动程序主机进程，并维护有关它们的状态信息。它还响应来自反射器的消息。驱动程序管理器作为 Windows 服务运行，并在安装第一个具有 UMDF 驱动程序的设备时启动。驱动程序管理器的一个实例处理所有驱动程序主机进程。只要系统上安装了由 UMDF 驱动程序控制的任何设备，驱动程序管理器必须始终运行。Microsoft 提供驱动程序管理器。

- **Host process.** The host process is the process in which the User Mode Driver runs. It is separate from the application process and the driver manager. It runs in the security credentials of a LocalService account, although it is not a Windows service. The host process contains the user mode device stack for the device. The device stack is visible to all applications across the system. Each instance of a device has its own device stack. Currently, each instance has a separate driver host process, too. The host process includes the following components:

- **主机进程。** 主机进程是用户模式驱动程序运行的进程。它与应用程序进程和驱动程序管理器分开。它以 LocalService 帐户的安全凭据运行，尽管它不是 Windows 服务。主机进程包含设备的用户模式设备堆栈。设备堆栈对系统中的所有应用程序可见。设备的每个实例都有自己的设备堆栈。目前，每个实例还具有单独的驱动程序主机进程。主机进程包含以下组件：

  - The UMDF driver is an in-process component object model (COM) component that controls the hardware from user mode.
  - The framework exposes the user mode DDI, which is a dynamic-link library (DLL) of COM-style objects that support the presentation, flow, and management of I/O, power, and Plug and Play requests to the driver:
  - The run-time environment dispatches I/O requests, loads the driver, constructs and destroys the user mode device stack, manages a user mode thread pool, and handles messages from the reflector and the driver manager.

  - UMDF 驱动程序是一种进程内组件对象模型 (COM) 组件，用于从用户模式控制硬件。
  - 框架公开用户模式 DDI，它是一种动态链接库 (DLL)，包含 COM 样式对象，用于向驱动程序提供 I/O、电源和即插即用请求的呈现、流和管理：
  - 运行时环境分发 I/O 请求，加载驱动程序，构建和销毁用户模式设备堆栈，管理用户模式线程池，并处理来自反射器和驱动程序管理器的消息。

The host process is a child process of the driver manager.

主机进程是驱动程序管理器的子进程。

**Kernel Mode Drivers**. Additional Kernel Mode Drivers can service each device. These device drivers are supplied either by Microsoft or by the device writer.

**内核模式驱动程序。** 每个设备可以由其他内核模式驱动程序提供服务。这些设备驱动程序由 Microsoft 或设备编写者提供。

### 3.2.1 UMDF 对象模型

UMDF drivers are object oriented and event driven. The driver and the framework create instances of objects that are required to support the driver’s device. The driver implements event callback interfaces to handle events that affect these objects.

UMDF 驱动程序是面向对象且事件驱动的。驱动程序和框架创建支持驱动程序设备所需的对象实例。驱动程序实现事件回调接口以处理影响这些对象的事件。

The objects and interfaces are based on the COM programming pattern.

对象和接口基于 COM 编程模式。

UMDF uses only a small subset of COM, specifically the COM lifetime model; it does not depend on the entire COM infrastructure and run-time library. The UMDF run-time environment loads the driver by reading information that is stored in the registry under the WDF service key.

UMDF 仅使用 COM 的一个小子集，具体来说是 COM 生命周期模型；它不依赖于整个 COM 基础结构和运行时库。UMDF 运行时环境通过读取存储在 WDF 服务密钥下的注册表信息来加载驱动程序。

UMDF uses only the query-interface and reference-counting features of COM. Every UMDF interface derives from IUnknown and therefore supports the QueryInterface, AddRef, and Release methods by default. The AddRef and Release methods manage object lifetime. The QueryInterface method enables other components to determine which interfaces the driver supports.

UMDF 仅使用 COM 的查询接口和引用计数功能。每个 UMDF 接口都派生自 IUnknown，因此默认支持 QueryInterface、AddRef 和 Release 方法。AddRef 和 Release 方法管理对象生命周期。QueryInterface 方法使其他组件能够确定驱动程序支持哪些接口。

### 3.2.2 UMDF 对象

UMDF manages a series of objects that are exposed to the User Mode Driver. UMDF creates some of these objects in response to application-triggered actions, such as an I/O request; the driver creates other objects by calling methods on UMDF interfaces.

UMDF 管理一系列公开给用户模式驱动程序的对象。UMDF 在响应应用程序触发的操作（例如 I/O 请求）时创建其中一些对象；驱动程序通过调用 UMDF 接口上的方法来创建其他对象。

For each type of object, UMDF defines one or more interfaces through which to manipulate instances of the object. The interfaces provide methods and properties. Methods define actions that can be taken on behalf of the object and return a status to indicate whether they succeeded or failed. Property operations set and get the attributes of the object and cannot fail. Some interfaces are implemented by UMDF, and others are implemented by the driver.

对于每种类型的对象，UMDF 定义一个或多个接口来操作对象的实例。接口提供方法和属性。方法定义可代表对象执行的操作，并返回状态以指示是否成功或失败。属性操作设置和获取对象的属性且不会失败。某些接口由 UMDF 实现，其他接口由驱动程序实现。

Table 3.1 lists all the UMDF object types and the interfaces that UMDF implements on each type.

表 3.1 列出了所有 UMDF 对象类型以及 UMDF 在每种类型上实现的接口。

| Type of Object | Interfaces | Description |
|---|---|---|
| Base object | IWDFObject | Exposes a base object for use as the driver requires. |
| Device | IWDFDevice | Exposes an instance of a device object. A driver typically has one device object for each device that it controls. |
| Driver | IWDFDriver | Exposes the driver object itself. Every driver has one driver object. |
| File | IWDFFile | Exposes a framework file object that was opened by the Win32 CreateFile function, through which applications can access the device. |
| | IWDFDriverCreatedFile | Exposes a framework file object that the driver created. |
| I/O queue | IWDFIoQueue | Exposes an I/O queue, which controls the flow of I/O in the driver. A driver can have any number of I/O queues. |
| I/O request | IWDFIoRequest | Exposes a request for device I/O. |
| I/O target | IWDFIoTarget | Represents the next-lower driver in the device stack, to which the driver sends I/O requests. |
| Memory | IWDFMemory | Exposes memory that the driver uses, typically an input or output buffer that is associated with an I/O request. |
| USB device | IWDFUsbTargetDevice | Exposes a USB device object that is an I/O target. Inherits from IWDFIoTarget. |
| USB interface | IWDFUsbInterface | Exposes an interface on a USB device. |
| USB pipe | IWDFUsbTargetPipe | Exposes a USB pipe that is an I/O target. Inherits from IWDFIoTarget. |

| 对象类型 | 接口 | 说明 |
|---|---|---|
| 基础对象 | IWDFObject | 公开基础对象，供驱动程序根据需要使用。 |
| 设备 | IWDFDevice | 公开设备对象的实例。驱动程序通常为其控制的每个设备具有一个设备对象。 |
| 驱动程序 | IWDFDriver | 公开驱动程序对象本身。每个驱动程序具有一个驱动程序对象。 |
| 文件 | IWDFFile | 公开由 Win32 CreateFile 函数打开的框架文件对象，应用程序可通过该对象访问设备。 |
| | IWDFDriverCreatedFile | 公开驱动程序创建的框架文件对象。 |
| I/O 队列 | IWDFIoQueue | 公开 I/O 队列，用于控制驱动程序中的 I/O 流。驱动程序可以拥有任意数量的 I/O 队列。 |
| I/O 请求 | IWDFIoRequest | 公开设备 I/O 请求。 |
| I/O 目标 | IWDFIoTarget | 表示设备堆栈中的下一较低驱动程序，驱动程序将 I/O 请求发送到该驱动程序。 |
| 内存 | IWDFMemory | 公开驱动程序使用的内存，通常是与 I/O 请求关联的输入或输出缓冲区。 |
| USB 设备 | IWDFUsbTargetDevice | 公开作为 I/O 目标的 USB 设备对象。继承自 IWDFIoTarget。 |
| USB 接口 | IWDFUsbInterface | 公开 USB 设备上的接口。 |
| USB 管道 | IWDFUsbTargetPipe | 公开作为 I/O 目标的 USB 管道。继承自 IWDFIoTarget。 |

The driver calls methods on these interfaces to perform operations on its objects. For example, UMDF implements the IWDFIoRequest interface, and the driver calls methods in this interface to retrieve the parameters for the I/O request.

驱动程序调用这些接口上的方法来对其对象执行操作。例如，UMDF 实现 IWDFIoRequest 接口，驱动程序调用该接口中的方法来检索 I/O 请求的参数。

For the driver, devices, queues, both the framework and the driver maintain objects. The driver-created objects are callback objects, on which the driver implements the callback interfaces that are required to service its device. A driver has one callback object, one device callback object for each device that it supports, and one queue callback object for each queue that it creates. The callback objects serve as the “context memory” for the driver.

对于驱动程序、设备和队列，框架和驱动程序都维护对象。驱动程序创建的对象是回调对象，驱动程序在其中实现为服务其设备所需的回调接口。驱动程序具有一个回调对象、为其支持的每个设备具有一个设备回调对象，以及为其创建的每个队列具有一个队列回调对象。回调对象充当驱动程序的“上下文内存”。

## 3.3 驱动程序回调接口

The driver implements callback interfaces to provide device-specific responses to events. Each callback interface is implemented on a specific object type. For example, Plug and Play callback interface (IPnpCallback, IPnpCallbackHardware, and IPnpCallbackSelfManagedIo) are implemented for device objects, and I/O queue callback interface (IQueueCallbackCreate, IQueueCallbackRead, and so forth) are implemented on I/O queue objects.

驱动程序实现回调接口以对事件提供特定于设备的响应。每个回调接口在特定对象类型上实现。例如，即插即用回调接口（IPnpCallback、IPnpCallbackHardware 和 IPnpCallbackSelfManagedIo）在设备对象上实现，I/O 队列回调接口（IQueueCallbackCreate、IQueueCallbackRead 等）在 I/O 队列对象上实现。

When a Plug and Play, power management, or I/O request arrives, UMDF calls methods in the driver’s callback interfaces to handle the associated events. For example, when UMDF receives a read request, it calls methods in the driver’s IQueueCallbackRead interface.

当即插即用、电源管理或 I/O 请求到达时，UMDF 会调用驱动程序回调接口中的方法来处理相关事件。例如，当 UMDF 接收到读取请求时，它会调用驱动程序 IQueueCallbackRead 接口中的方法。

A driver implements callback interfaces only for the events that are important to its operation. When the event occurs for an object, the framework invokes the callback for that object. For example, the unexpected removal of a device is a Plug and Play event. If a device can be removed unexpectedly, its driver should implement the IPnpCallback interface (which includes the OnSurpriseRemoval method) to perform device-specific operations upon ejection. When the Plug and Play manager sends a surprise-removal notification for the device, UMDF calls the OnSurpriseRemoval method with a pointer to the IWDFDevice interface for the device that has been removed.

驱动程序仅为对其运行重要的事件实现回调接口。当对象发生事件时，框架会调用该对象的回调。例如，设备的意外移除是一个即插即用事件。如果设备可能被意外移除，其驱动程序应实现 IPnpCallback 接口（其中包含 OnSurpriseRemoval 方法）以在弹出时执行特定于设备的操作。当即插即用管理器为设备发送意外移除通知时，UMDF 会调用 OnSurpriseRemoval 方法，并传递指向已移除设备的 IWDFDevice 接口的指针。

For most events, a driver can either provide a callback interface or allow UMDF to perform a default action in response. For a few events, however, a driver-specific callback is required. For example, adding a

对于大多数事件，驱动程序可以提供回调接口，也可以允许 UMDF 执行默认操作来响应。但是，对于少数事件，需要特定于驱动程序的回调。例如，添加一个

