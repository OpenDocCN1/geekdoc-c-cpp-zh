

## 9.4.9.5 USBFIFO API 函数

本组涵盖以下 API 函数：

- USBFIFOAddrGet() – 返回给定端点的绝对 FIFO 地址。
- USBFIFOConfigGet() – 返回端点的 FIFO 配置。
- USBFIFOConfigSet() – 设置端点的 FIFO 配置。
- USBFIFOFlush() – 强制刷新端点的 FIFO。
- USBFrameNumberGet() – 获取当前帧号。

表 9.27 列出了这些 API 函数及其原型。

## 9.4.9.6 USBInterrupt API 函数

本组涵盖以下 API 函数：

- USBIntEnableControl() – 启用给定 USB 控制器上的控制中断。
- USBIntDisableControl() – 禁用给定 USB 控制器上的控制中断。
- USBIntEnableEndpoint() – 启用给定 USB 控制器上的端点中断。
- USBIntDisableEndpoint() – 禁用给定 USB 控制器上的端点中断。
- USBIntRegister() – 为 USB 控制器注册中断处理程序。
- USBIntStatusControl() – 返回给定 USB 控制器上的控制中断状态。
- USBIntStatusEndpoint() – 返回给定 USB 控制器上的端点中断状态。
- USBIntUnregister() – 注销 USB 控制器的中断处理程序。

表 9.28 列出了这些 API 函数及其原型。为节省空间，我们仅讨论 Enable 和 Register API 函数。

### 表 9.27. USBFIFO API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| uint32_t USBFIFOAddrGet(uint32_t ui32Base, uint32_t ui32Endpoint) | ui32Base 指定 USB 模块基地址。ui32Endpoint 指定要返回的端点的 FIFO 地址。 | 返回 FIFO 的实际物理地址。当 USB 与 uDMA 控制器配合使用且源地址或目标地址必须设置为给定端点的物理 FIFO 地址时，需要此地址。 |
| void USBFIFOConfigGet(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t *pui32FIFOAddress, uint32_t *pui32FIFOSize, uint32_t *pui32Flags) | ui32Base 指定 USB 模块基地址。ui32Endpoint 是 FIFO 的起始端点。pui32FIFOSize 是由 USB_FIFO_SZ_... 值之一指定的 FIFO 大小。ui32Flags 指定要从 FIFO 配置中检索的信息。 | 返回给定端点的 FIFO 起始地址和大小。pui32FIFOAddress 参数返回端点 FIFO 的起始地址。ui32Flags 参数指定是返回端点的 OUT 端点 IN FIFO 还是 OUT FIFO 大小。如果设置了 USB_DEV_OPTION_OTG_DEV 选项，则 ui32Flags 参数必须为 USB_EP_DEV_OUT 或 USB_EP_DEV_IN。 |
| void USBFIFOConfigSet(uint32_t ui32Base, uint32_t ui32Endpoint, uint32_t ui32Address, uint32_t ui32FIFOSize, uint32_t ui32Flags) | ui32Base 指定 USB 模块基地址。ui32Endpoint 是 FIFO 的起始端点。ui32Address 是 FIFO 的起始地址。ui32FIFOSize 是由 USB_FIFO_SZ_... 值之一指定的 FIFO 大小。ui32Flags 指定要在 FIFO 配置中设置的信息。 | 为给定端点配置 FIFO 起始 RAM 地址和大小。端点必须具有动态可配置的 FIFO，因此不得为端点 0 调用此函数。ui32FIFOSize 必须是 USB_FIFO_SZ_... 中的值之一。ui32Address 值必须是 8 字节的倍数，且 ui32FIFOSize 值必须是 8 字节的倍数，并直接指示 USB 控制器内部 RAM 中的起始地址。ui32Flags 参数指示 FIFO 为 IN 和 OUT 端点共享 (USB_FIFO_SZ_SHARED) 或指定 FIFO 内存。 |
| void USBFIFOFlush(uint32_t ui32Base, uint32_t ui32Endpoint) | ui32Base 指定 USB 模块基地址。ui32Endpoint 是要访问的端点。 | 强制 USB 控制器刷新 FIFO 中的数据。该函数可由主机或设备控制器调用，且仅影响给定端点的 FIFO。 |
| uint32_t USBFrameNumberGet(uint32_t ui32Base) | ui32Base 指定 USB 模块基地址。 | 此函数返回最后接收的帧号。 |

### 表 9.28. USBInterrupt API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void USBIntEnableControl(uint32_t ui32Base, uint32_t ui32EPFlags) | ui32Base 指定 USB 模块基地址。ui32EPFlags 指定要启用的控制中断。 | 启用 ui32Base 参数指定的 USB 控制器的控制中断。ui32EPFlags 指定要启用的控制中断。传递到 ui32EPFlags 参数的标志必须是以 USB_INTCTRL_ 开头的标志，而不是任何其他 USB_INT 标志。 |
| void USBIntEnableEndpoint(uint32_t ui32Base, uint32_t ui32EPFlags) | ui32Base 指定 USB 模块基地址。ui32EPFlags 指定要启用的端点中断。 | 启用 ui32Base 参数指定的 USB 控制器的端点中断。ui32EPFlags 指定要启用的端点中断。传递到 ui32EPFlags 参数的标志必须是以 USB_INTEP_ 开头的标志，而不是任何其他 USB_INT 标志。 |
| void USBIntRegister(uint32_t ui32Base, void (*pfnHandler)(void)) | ui32Base 指定 USB 模块基地址。pfnHandler 是 USB 中断发生时要调用的函数的指针。 | 注册在发生 USB 中断时要调用的处理程序，并在中断控制器中启用全局 USB 中断。特定设备中断必须通过单独调用 USBIntEnable() 来启用。中断处理程序有责任清除中断源。USBIntStatusControl() 和 USBIntStatusEndpoint() 和 USBIntStatusEndpoint() 可用于确定中断源。 |
| uint32_t USBIntStatusControl(uint32_t ui32Base) | ui32Base 指定 USB 模块基地址。 | 读取 USB 控制器的控制中断状态。此调用仅返回控制中断的当前状态，端点中断状态通过调用 USBIntStatusEndpoint() 返回。返回的位值在第二个值列表中定义。此调用清除所有控制状态中断的源。以下是所有 USB_INTCTRL_ 标志及其来源节点的含义：USB_INTCTRL_ALL - 所有状态中断。USB_INTCTRL_CONTROL() - 这些标志中的一些仅在主机模式下有效，一些仅在设备模式下有效，一些在两种模式下均有效。USB_INTCTRL_BABBLE - USB 设备已检测到 USB_INTCTRL_VBUS_ERR - 发生 VBUS 错误（仅主机）。USB_INTCTRL_RESUME - 检测到电缆 A 侧的会话请求 USB_INTCTRL_SESSION - 检测到会话结束（仅设备）USB_INTCTRL_DISCONNECT - 检测到设备断开连接（仅主机）USB_INTCTRL_CONNECT - 检测到设备连接（仅主机）USB_INTCTRL_SOF - 检测到帧开始 USB_INTCTRL_BABBLE - USB 控制器检测到设备在帧结束后仍在发送信号（仅主机）USB_INTCTRL_RESET - 设备检测到复位信号（仅设备）USB_INTCTRL_RESUME - 检测到恢复信号。USB_INTCTRL_SUSPEND - 设备检测到挂起信号（仅设备）USB_INTCTRL_DETECT - OTG 电缆模式检测已完成（仅 OTG）USB_INTCTRL_POWER_FAULT - 检测到电源故障（仅主机） |
| uint32_t USBIntStatusEndpoint(uint32_t ui32Base) | ui32Base 指定 USB 模块基地址。 | 读取 USB 控制器的端点中断状态。此调用仅返回端点中断的当前状态，控制中断状态通过调用 USBIntStatusControl() 返回。返回的位值在第二个值列表中定义。此调用清除所有端点中断的源。返回的位值在 USB_INTEP_ 值中定义。USB_INTEP_RX - 所有接收端点中断 USB_INTEP_TX - 所有发送端点中断 USB_INTEP_EP0 - 使用所有端点同时处理主机和设备模式。此调用清除所有端点中断的源。 |

