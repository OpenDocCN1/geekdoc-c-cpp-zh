

表 8.18. SSI 模块数据处理函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void SSIDataPut( uint32_t ui32Base, uint32_t ui32Data ) | ui32Base 指定 SSI 模块基地址。ui32Data 是要通过 SSI 传输的数据。 | 将数据放入指定 SSI 的发送 FIFO 中。如果发送 FIFO 中没有可用空间，此函数会等待直到有空间可用后再返回。硬件会丢弃 ui32Data 的高 32-N 位，其中 N 是由 SSIConfigSetExpClk() 配置的数据宽度。如果 SSI 配置为 8 位数据宽度，则会丢弃 ui32Data 的高 24 位。 |
| int32_t SSIDataPutNonBlocking( uint32_t ui32Base, uint32_t ui32Data ) | ui32Base 指定 SSI 模块基地址。ui32Data 是要通过 SSI 传输的数据。 | 将数据放入指定 SSI 模块的发送 FIFO 中。如果 FIFO 中没有空间，则此函数返回零。 |
| void SSIDataGet( uint32_t ui32Base, uint32_t *pui32Data ) | ui32Base 指定 SSI 模块基地址。pui32Data 是指向存储通过 SSI 接收的数据的位置的指针。 | 从指定 SSI 的接收 FIFO 中获取接收到的数据，并将其放入 pui32Data 参数指定的位置。如果没有可用数据，此函数会等待直到接收到数据后再返回。写入 pui32Data 的值中只有低 N 位包含有效数据，其中 N 是由 SSIConfigSetExpClk() 配置的数据宽度。 |

所有 SSI 模块在用于传输和接收任何串行数据之前，都必须初始化并配置到正确的工作模式。但是，这些初始化和配置必须在 SSI 模块禁用时执行。这意味着如果 SSI 已启用，则无法执行任何初始化和配置工作。

SSIBusy() 函数可以返回一个布尔值，以指示 SSI 是忙还是空闲。返回 True 表示 SSI 模块正在忙于工作，False 表示 SSI 模块空闲，任何新数据都可以发送给它以开始新的传输。

## 8.3.8.3 SSI 模块数据处理函数

表 8.18 显示了一些常用且重要的 SSI 模块数据处理 API 函数。

SSIDataPut() 和 SSIDataPutNonBlocking() 函数功能相似，两者都用将要传输的数据放入指定 SSI 模块的发送 FIFO 中。但是，SSIDataPut() 会一直等待并放置数据，直到发送 FIFO 中有可用空间。SSIDataPutNonBlocking() 如果发送 FIFO 中没有可用空间，则永远不会等待，而是直接返回零。

类似情况也适用于 SSIDataGet() 和 SSIDataGetNonBlocking() 函数。

对于 SSIDataPut() 和 SSIDataPutNonBlocking() 函数，高 32-N 位数据会被忽略，只有低 N 位数据会被传输到发送 FIFO。这个 N 是在 SSIConfigSetExpClk() 函数中定义的数据宽度。同样，在使用 SSIDataGet() 和 SSIDataGetNonBlocking() 函数从指定接收 FIFO 接收数据时，只有低 N 位数据被视为有效数据项。

表 8.19. SSI 模块中断处理函数。

| API 函数 | 参数 | 描述 |
| :--- | :--- | :--- |
| void SSIIntRegister( uint32_t ui32Base, void (*pfnHandler)(void)) | ui32Base 指定 SSI 模块基地址。pfnHandler 是指向在发生同步串行接口中断时被调用的函数的指针。 | 注册在发生 SSI 中断时被调用的处理程序。此函数在中断控制器中启用全局中断；特定的 SSI 中断必须通过 SSIIntEnable() 启用。中断处理程序有责任通过 SSIIntClear() 清除中断源。 |
| void SSIIntEnable( uint32_t ui32Base, uint32_t ui32IntFlags) | ui32Base 指定 SSI 模块基地址。ui32IntFlags 是要启用的中断源的位掩码。 | 启用指示的 SSI 中断源。只有启用的源才能反映到处理器中断；禁用的源对处理器没有影响。ui32IntFlags 参数可以是 SSI_TXFF、SSI_RXFF、SSI_RXTO 或 SSI_RTORM 值中的任意一个。 |
| void SSIIntDisable( uint32_t ui32Base, uint32_t ui32IntFlags) | ui32Base 指定 SSI 模块基地址。ui32IntFlags 是要禁用的中断源的位掩码。 | 禁用指示的 SSI 中断源。ui32IntFlags 参数可以是 SSI_TXFF、SSI_RXFF、SSI_RXTO、SSI_RTORM 值中的任意一个。 |
| void SSIIntClear( uint32_t ui32Base, uint32_t ui32IntFlags) | ui32Base 指定 SSI 模块基地址。ui32IntFlags 是要清除的中断源的位掩码。 | 清除指定的 SSI 中断源，使其不再断言。此函数必须在中断处理程序中调用，以防止退出时中断立即再次触发。ui32IntFlags 参数可以由 SSI_RXTO 和 SSI_RTORM 中的一个或两个组成。 |
| uint32_t SSIIntStatus( uint32_t ui32Base, bool bMasked) | ui32Base 指定 SSI 模块基地址。如果需要原始中断状态，bMasked 为 False；如果需要屏蔽中断状态，bMasked 为 true。 | 返回 SSI 模块的中断状态。可以返回原始中断状态或允许反映到处理器的中断状态。 |

## 8.3.8.4 SSI 模块中断源和处理函数

表 8.19 显示了一些常用且重要的 SSI 模块中断处理 API 函数。

在所选 SSI 模块处理和响应任何中断之前，必须执行 API 函数 SSIIntRegister() 来注册相关的中断处理程序，以便在中断发生时响应。此函数的第二个参数是处理程序子程序的指针或 ISR 的入口地址。

SSIIntEnable()、SSIIntDisable() 和 SSIIntClear() API 函数的参数 ui32IntFlags 是所选中断源的位掩码。相应的位值为 1 表示选中相关中断源，否则如果某位为 0，则不包含相关中断源。对于这些中断源，应使用一些系统宏。

对于 SSIIntStatus() 函数，第二个参数 bMasked 是一个布尔变量。当它为 True 时，表示需要并返回屏蔽中断状态。但是，如果此值为 False，则只需要并返回原始中断状态。

现在让我们使用一个示例项目来说明如何使用这些 API 函数来构建一个项目，以通过 SSI 模块访问和连接一些串行外设。

## 8.3.8.5 使用 SSI 模块构建串行外设接口示例项目

在本节中，我们使用 SSI 相关 API 函数构建一个接口项目，以访问并在 LCD 设备上显示所需的字母和数字。我们可以修改在第 8.3.5.4 节中构建的 DRALCD 项目，并使用相关 API 函数替代直接寄存器访问方法，通过 74VHCT95S 访问和连接 LCD 控制器 SPLC780。

### 8.3.8.5.1 创建新的软件驱动程序模型项目 SDLC D

执行以下操作以创建新项目 SDLC D：

- 1. 打开 Windows 资源管理器窗口，在 C:\ARM Class Projects\Chapter 8 文件夹下创建一个名为 SDLC D 的新文件夹。
- 2. 打开 Keil® ARM-MDK μVision5，转到 Project\New μVision Project 菜单项以创建新的 μVision 项目。在打开的向导中，浏览到上面第 1 步中创建的新文件夹 SDLC D。在文件名框中输入 SDLC D，然后单击保存按钮创建此项目。
- 3. 在下一个向导中，您需要为该项目选择设备（MCU）。展开三个图标：Texas Instruments、Tiva C Series 和 TM4C123x Series，然后通过单击从列表中选择目标设备 TM4C123GH6PM。单击确定以关闭此向导。
- 4. 接下来将打开软件组件向导，您需要使用此向导为项目设置软件开发环境。展开两个图标：CMSIS 和 Device，在 Sel. 列中勾选 CORE 和 Startup 复选框，然后单击确定按钮，因为我们需要这两个组件来构建项目。

由于此项目稍长，因此需要一个头文件和一个 C 源文件。

### 8.3.8.5.2 创建头文件 SDLC D.h

创建一个名为 SDLC D.h 的新头文件，并将图 8.40 所示的代码输入到此文件中。由于代码简单直接，无需解释。这六个附加头文件是系统头文件，用于定义本项目中将使用的相关 API 函数的协议。两个宏 GPIO_PB7_SSI2TX 和 GPIO_PB4_SSI2CLK 用于定义两个特殊引脚 PB7 和 PB4，以使它们作为 SSI2 功能引脚工作，而不是 GPIO 引脚。

### 8.3.8.5.3 创建 C 源文件 SDLC D.c

创建一个名为 SDLC D.c 的新 C 文件，并将图 8.41 所示的代码输入到此 C 文件中。

在本项目中，我们希望在 LCD 的第一行显示“WELCOME to JCSU”，并在 LCD 第二行的中心显示“GOOD JOB”。因此，使用函数 LCD_Cmd(0xC4) 来选择第二行第一个字母的 DDRAM 位置或地址，以使第二行的字母位于中心。请参阅图 8.30 以获取有关此起始位置或 DDRAM 地址及该函数的更多详细信息。

现在让我们仔细查看这段代码，看看它是如何工作的。对于从项目 DRALCD.c 复制的代码，我们将跳过它们，只关注新添加的 API 函数。

- 1. LCD_Init() 函数在第 7 行被调用，以初始化和配置 LCD 控制器，使其准备好接口和控制 LCD 面板。

