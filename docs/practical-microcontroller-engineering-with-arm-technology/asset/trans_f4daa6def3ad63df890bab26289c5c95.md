

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void UARTClockSourceSet( uint32_t ui32Base, uint32_t ui32Source ) | ui32Base 是 UART 端口的基地址。ui32Source 是 UART 的波特时钟源。 | 为指定的 UART 选择波特时钟源。可能的波特时钟源为系统时钟 (UART_CLOCK_SYSTEM) 或精度内部振荡器 (UART_CLOCK_PIOSC)。 |
| uint32_t UARTClockSourceGet( uint32_t ui32Base ) | ui32Base 是 UART 端口的基地址。 | 获取指定 UART 的波特时钟源。波特时钟源为系统时钟 (UART_CLOCK_SYSTEM) 或精度内部振荡器 (UART_CLOCK_PIOSC)。 |

### 8.5.7.2 配置和控制 UART 模块的 API 函数

此组涉及六个常用 API 函数。表 8.38 显示了这些函数。此组中最常用和最重要的 API 函数是 UARTConfigSetExpClk() 和 UARTEnable()，因为它们直接用于配置和控制 UART 模块。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void UARTConfigSetExpClk( uint32_t ui32Base, uint32_t ui32UARTClk, uint32_t ui32Baud, uint32_t ui32Config ) | ui32Base 是 UART 端口的基地址。ui32UARTClk 是提供给 UART 模块的时钟频率。ui32Baud 是所需的波特率。ui32Config 是端口的数据格式（数据位数、停止位数和奇偶性）。 | 为指定的数据格式配置 UART 以进行操作。ui32Config 参数是三个值的逻辑 OR：数据位数、停止位数和奇偶性。UART_CONFIG_WLEN_8、UART_CONFIG_WLEN_7、UART_CONFIG_WLEN_6 和 UART_CONFIG_WLEN_5 从每字节八到五个数据位进行选择。UART_CONFIG_STOP_ONE 和 UART_CONFIG_STOP_TWO 选择一个或两个停止位。UART_CONFIG_PAR_NONE、UART_CONFIG_PAR_EVEN、UART_CONFIG_PAR_ODD、UART_CONFIG_PAR_ONE 和 UART_CONFIG_PAR_ZERO 选择奇偶位（分别为无奇偶位、偶校验位、奇校验位、奇偶位始终为一、奇偶位始终为零）。外设时钟是处理器时钟。系统时钟的频率是 SysCtlClockGet() 返回的值，或者如果它是常数，可以显式地硬编码。 |
| void UARTEnable( uint32_t ui32Base ) | ui32Base 是 UART 端口的基地址。 | 启用 UART 以及发送和接收 FIFO。 |
| void UARTDisable( uint32_t ui32Base ) | ui32Base 是 UART 端口的基地址。 | 禁用 UART，等待当前字符传输结束，并刷新发送 FIFO。 |
| void UARTParityModeSet( uint32_t ui32Base, uint32_t ui32Parity ) | ui32Base 是 UART 端口的基地址。ui32Parity 指定要使用的奇偶性类型。 | 配置用于发送和接收时期望的奇偶性类型。UART_CONFIG_PAR_NONE、UART_CONFIG_PAR_EVEN、UART_CONFIG_PAR_ODD、UART_CONFIG_PAR_ONE 或 UART_CONFIG_PAR_ZERO。最后两个参数允许直接控制奇偶位；它始终基于模式为一或零。 |
| void UARTDMAEnable( uint32_t ui32Base, uint32_t ui32DMAFlags ) | ui32Base 是 UART 端口的基地址。ui32DMAFlags 是要启用的 DMA 功能的位掩码。 | UART 可以配置为使用 DMA 进行发送或接收，并在发生错误时禁用。ui32DMAFlags 参数是以下任意值的逻辑 OR：UART_DMA_RX - 为接收启用 DMA；UART_DMA_TX - 为发送启用 DMA；UART_DMA_ERR_RXSTOP - 在 UART 错误时禁用 DMA 接收。 |
| void UARTDMADisable( uint32_t ui32Base, uint32_t ui32DMAFlags ) | ui32Base 是 UART 端口的基地址。ui32DMAFlags 是要禁用的 DMA 功能的位掩码。 | 此函数用于禁用由 UARTDMAEnable() 启用的 UART DMA 功能。指定的 UART DMA 功能被禁用。ui32DMAFlags 参数是 UART_DMA_TX、UART_DMA_RX 或 UART_DMA_ERR_RXSTOP 任意值的逻辑 OR。UART_DMA_RX - 禁用接收的 DMA；UART_DMA_TX - 禁用发送的 DMA；UART_DMA_ERR_RXSTOP - 在 UART 错误时不禁用 DMA 接收。 |

### 8.5.7.3 UART 发送和接收数据 API 函数

此组涉及七个常用 API 函数。表 8.39 显示了这些函数。

UARTCharPut() 和 UARTCharPutNonBlocking() 之间的区别在于，前者会等待发送 FIFO 中有可用空间，然后将字符放入发送 FIFO，而后者不会进行此等待，仅在有可用空间时将字符放入发送 FIFO；如果发送 FIFO 中没有可用空间，则不执行任何操作并返回主程序。UARTCharGet() 和 UARTCharGetNonBlocking() 函数的情况类似。

在为选定的 UART 模块发送和接收数据之前，应定期调用 UARTSpaceAvail() 和 UARTCharsAvail() 函数。

### 8.5.7.4 UART 中断处理 API 函数

此组涉及七个常用 API 函数。表 8.40 显示了这些函数。

启用和响应中断的操作顺序通常如下：

- 使用 UARTIntRegister() 函数先注册中断处理程序。
- 使用 UARTFIFOLevelSet() 函数设置触发发送和接收中断的级别。此函数很重要，必须正确配置。

要使用单个字节（无论是发送还是接收）来触发中断，应使用 UART_FIFO_TX1_8 和 UART_FIFO_RX1_8。

### 表 8.39. UART 发送和接收数据 API 函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void UARTCharPut(uint32_t ui32Base, unsigned char uData) | ui32Base 是 UART 端口的基地址。uData 是要传输的字符。 | 将字符 uData 发送到指定端口的发送 FIFO。如果发送 FIFO 中没有可用空间，此函数会等待直到有可用空间后再返回。 |
| int32_t UARTCharGet(uint32_t ui32Base) | ui32Base 是 UART 端口的基地址。 | 从指定端口的接收 FIFO 获取一个字符。如果没有可用字符，此函数返回零。 |
| boolean UARTCharPutNonBlocking(uint32_t ui32Base, unsigned char uData) | ui32Base 是 UART 端口的基地址。uData 是要传输的字符。 | 将字符 uData 写入指定端口的发送 FIFO。如果发送 FIFO 中有可用空间，此函数返回 true，否则返回 false，应用程序必须稍后重试该函数。如果字符成功放入发送 FIFO，则返回 true；否则返回 false。 |
| int32_t UARTCharGetNonBlocking(uint32_t ui32Base) | ui32Base 是 UART 端口的基地址。 | 从指定端口接收一个字符。返回从指定端口读取的字符，强制转换为 int32_t。此函数不阻塞，因此如果接收缓冲区中没有字符，则返回 -1；如 UARTCharsAvail() 所示，在尝试调用此函数获取数据之前应先调用 UARTCharsAvail()。 |
| boolean UARTCharsAvail(uint32_t ui32Base) | ui32Base 是 UART 端口的基地址。 | 返回一个标志，指示接收 FIFO 中是否有可用数据。如果接收 FIFO 中有数据，则返回 true；如果没有数据，则返回 false。 |
| boolean UARTSpaceAvail(uint32_t ui32Base) | ui32Base 是 UART 端口的基地址。 | 返回一个标志，指示发送 FIFO 中是否有可用空间。如果发送 FIFO 中有可用空间，则返回 true；如果发送 FIFO 中没有可用空间，则返回 false。 |
| void UARTBreakCtl(uint32_t ui32Base, boolean bBreakState) | ui32Base 是 UART 端口的基地址。bBreakState 控制输出电平。 | 当 bBreakState 设置为 true 时调用此函数会在 UART 上断言断开条件。当 bBreakState 设置为 false 时调用此函数会移除断开条件。为了正确传输断开命令，断开必须至少断言两个完整帧。 |

