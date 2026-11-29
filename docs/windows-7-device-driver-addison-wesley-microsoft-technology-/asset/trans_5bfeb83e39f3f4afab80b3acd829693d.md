

IPnpCallbackHardware 接口，在特定时间点提供可被调用的方法。如果设备不需要此类干预，其驱动程序不实现该接口。

如果您熟悉 WDM 驱动程序，可能记得每当系统电源状态发生变化时，WDM 驱动程序都必须为其设备确定正确的电源状态，然后发出电源管理请求，在适当的时间将设备置于该状态。UMDF 状态机会自动处理系统电源事件到设备电源事件的转换，并通知驱动程序

- 当系统休眠或进入睡眠状态时，将设备转换为低功耗状态。
- 当系统恢复时，将设备恢复到全功率状态。

UMDF 在设备父/子关系中会自动提供正确的行为。如果父设备和子设备都已断电，而子设备必须通电，UMDF 会自动将父设备恢复到全功率状态，然后再为子设备通电。

为实现这些电源转换，驱动程序实现 IPnpCallback 和 IPnpCallbackHardware 接口。这两个接口中的方法按定义顺序调用，且每个方法都遵循一个“协定”，以确保在调用驱动程序执行操作时，设备和系统都处于特定状态。

此外，框架已接收但尚未传递给设备驱动程序的请求可能会影响设备的电源状态。如果驱动程序已为电源管理配置了队列，框架可以在将请求传递给驱动程序之前自动恢复设备电源。它还可以响应即插即用和电源事件自动停止和启动队列。

## 3.12 设备枚举和启动

为使设备准备好运行，UMDF 按固定顺序调用驱动程序的回调例程。

以下显示了参与将设备带入完全运行状态的驱动程序的回调，从以下步骤底部的 DeviceArrived 状态开始。

### 设备操作结束序列

- 1. 启用自管理 I/O（如果驱动程序支持）。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoInit 或 OnSelfManagedIoRestart
- 2. 启动电源管理的队列。
  - （仅在电源关断期间 UMDF 先前调用了 IQueueCallbackIoStop::OnIoStop 时才调用。）
  - IQueueCallbackIoResume::OnIoResume
- 3. 通知驱动程序状态更改。
  - IPnpCallback::OnD0Entry
  - 如果设备处于低功耗状态，则从此处重新开始
- 4. 为电源准备硬件。
  - IPnpCallbackHardware::OnPrepareHardware
  - 如果正在重新平衡资源，则从此处重新开始
- 5. 创建设备对象。
  - IDriverEntry::OnDeviceAdd
  - 设备已到达
  - 启动上述序列

在上述步骤的底部，设备不存在于系统上。当用户插入设备时，UMDF 首先调用驱动程序的 IDriverEntry::OnDeviceAdd 回调，以便驱动程序可以创建表示设备的设备对象。UMDF 继续通过上述序列向上调用驱动程序的回调例程，直到设备进入运行状态。如果设备是因为 PnP 管理器正在重新平衡系统资源而停止，或者设备物理上存在但不在工作状态，则不需要执行所有步骤，如序列所示。

## 3.13 设备电源关断和移除

UMDF 可能出于多种原因将设备从运行状态移除：

- 将设备置于低功耗状态，因为系统正在进入睡眠状态
- 重新平衡资源
- 在用户请求有序移除后移除设备
- 响应用户在设备管理器中的请求禁用设备

以下显示了参与电源关断和移除的回调序列。序列从以下序列顶部开始，设备处于工作电源状态（D0）。

### 设备操作启动序列

- 1. 挂起自管理 I/O。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoSuspend
- 2. 停止电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop
- 3. 通知驱动程序状态更改。
  - IPnpCallback::OnD0Exit
  - 如果正在转换到低功耗状态，则在此处停止
- 4. 释放硬件（如果目标设备状态为 WdPowerDeviceD3Final，则不调用）。
  - IPnpCallbackHardware::OnReleaseHardware
  - 如果正在重新平衡资源，则在此处停止
- 5. 清除电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop
- 6. 刷新 I/O 缓冲区（如果驱动程序支持自管理 I/O）。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoFlush
- 7. 清除非电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop
- 8. 清理 I/O 缓冲区（如果驱动程序支持自管理 I/O）。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoCleanup

**设备移除结束序列**

如前序列所示，UMDF 电源关断和移除序列涉及以 UMDF 调用使设备进入运行状态的方法的相反顺序调用相应的“撤销”回调。

### 3.13.1 意外移除序列

如果用户未经警告移除设备，只需拔下设备而不使用设备管理器或“安全删除硬件”实用程序，则该设备被视为意外移除。发生这种情况时，UMDF 遵循略有不同的移除序列。如果另一个驱动程序使设备状态无效（例如，内核模式驱动程序调用 IoInvalidateDeviceState），即使设备物理上存在，UMDF 也会遵循意外移除序列。

在意外移除序列中，UMDF 调用 IPnpCallback::OnSurpriseRemoval 回调以通知驱动程序设备已意外移除。不保证此回调与移除序列中的其他回调按任何特定顺序发生。

所有可移动设备的驱动程序都必须确保关闭和启动路径中的回调都能处理失败，特别是由硬件移除引起的失败。如果尝试访问硬件无限期等待，反射器会对驱动程序超时。

以下序列显示了意外移除序列。

### 设备意外移除

**如果设备处于工作状态，请从此处开始**

- 1. 挂起自管理 I/O。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoSuspend
- 2. 停止电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop
- 3. 通知驱动程序状态更改。
  - IPnpCallback::OnD0Exit

**如果设备不处于工作状态，请从此处开始**

- 4. 释放硬件。
  - IPnpCallbackHardware::OnReleaseHardware
- 5. 清除电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop

- 6. 刷新 I/O 缓冲区（如果驱动程序支持自管理 I/O）。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoFlush
- 7. 清除非电源管理的队列。
  - IQueueCallbackIoStop::OnIoStop
- 8. 清理 I/O 缓冲区（如果驱动程序支持自管理 I/O）。
  - IPnpCallbackSelfManagedIo::OnSelfManagedIoCleanup

**移除处理完成**

如果设备在移除时不在工作状态，UMDF 将从 IPnpCallbackHardware::OnReleaseHardware 方法开始。它会省略中间步骤，这些步骤在设备退出工作状态时已经执行。

## 3.14 生成、测试和调试

与内核模式驱动程序一样，UMDF 驱动程序使用 Windows 驱动程序工具包 (WDK) 生成。WDK 包含生成 UMDF 驱动程序所需的库和头文件，以及示例代码和生成脚本。

WDK 包含用于 UMDF 驱动程序的调试器扩展库。调试器扩展适用于 CDB、NTSD 和 WinDbg。UMDF 驱动程序可以在用户模式或内核模式下进行调试。调试用户模式驱动程序类似于调试服务。还包含符号文件以帮助调试。

UMDF 驱动程序可以使用 Windows 事件跟踪 (ETW) 生成驱动程序事件的跟踪日志。可以使用 WDK 提供的跟踪工具查看日志。

Microsoft 提供的用户模式组件会启动跟踪会话，记录其活动并记录驱动程序挂起、超时和故障等事件。UMDF 具有始终启用的集成验证代码。如果驱动程序错误地使用 UMDF DDI 或传递了不正确的参数，验证程序会在系统日志文件目录中保存内存转储，并可选择创建 Windows 错误报告。跟踪日志文件和错误报告可选择发送到 Microsoft Windows 错误报告 (WER) 服务。WER 捕获软件崩溃数据并支持

