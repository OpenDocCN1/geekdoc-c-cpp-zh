

- 9. 调用 `I2CMasterInitExpClk()` API 函数，将 I2C0 模块设置为以 100-Kbps 速率工作的主机。此函数使用三个参数。第一个是该模块的基地址 `I2C0_BASE`。第二个可以直接输入实际系统时钟频率，例如 `16000000`（16MHz），或通过调用系统函数 `SysCtlClockGet()` 获取。第三个是布尔值，`false` 表示速率为 100 Kbps。

- 10. 调用 `I2CSlaveEnable()` API 函数以启用 I2C0 的从机模式。

- 11. 调用 `I2CSlaveInit()` API 函数来初始化和配置 I2C0 的从机模式。此函数使用两个参数。第一个是 I2C 模式的基地址，第二个是从机地址，即上面定义的 `SLAVE_ADDRESS` (`0x3C`)。

- 12. 使用 `I2CMasterSlaveAddrSet()` API 函数设置主机在发送或接收开始时要发送的从机地址。此函数使用三个参数；第一个是 I2C 模式的基地址，第二个是从机地址，第三个是布尔值。如果为 `true`，主机发起从从机读取操作；如果为 `false`，主机发起向从机设备写入操作。

以下代码用于主机向从机发送数据。

- 13. 使用 `for()` 循环允许主机向从机发送三个字符 `I`、`2` 和 `C`。局部变量 `ui32Index` 用作循环计数器。

- 14. 在 `for()` 循环内部，调用 `I2CMasterDataPut()` API 函数将要发送的字符放到主机 SDA 线上。此函数使用两个参数。第一个是 `I2C0_BASE`，第二个是要发送的数据，可以使用局部变量数组 `pui32DataTx[ui32Index]`。

- 15. 使用 `I2CMasterControl()` API 函数定义数据发送状态。此函数使用两个参数；第一个是 `I2C0_BASE`，第二个是用于指示数据传输状态的宏 `I2C_MASTER_CMD_SINGLE_SEND`。

- 16. 使用 `while()` 循环监控并等待数据发送出去并已被从机接收。循环条件可以是 `I2CSlaveStatus(I2C0_BASE)` API 函数与宏 `I2C_SLAVE_ACT_RREQ` 之间的按位与运算。该宏表示 I2C 主机已向 I2C0 从机模块发送数据。如果此按位与结果为 `false`，表示从机尚未接收到来自主机的此请求；`while()` 循环将继续等待，直到从此按位与运算获得 `true`，这表示从机已接收到来自主机的此数据发送请求。

- 17. 然后可以使用局部变量数组 `pui32DataRx[ui32Index]` 通过调用 `I2CSlaveDataGet()` API 函数从从机接收字符。此函数返回 32 位数据，因此应使用 `(char)` 转换器将其转换为 char 数据。

- 18. 使用另一个 `while()` 循环等待主机不再忙碌，然后可以使用此 `for()` 循环发送下一个字符。循环条件是 API 函数 `I2CMasterBusy()`。

以下代码用于主机从从机接收数据。

- 19. 使用 `for()` 循环将 `pui32DataRx[ui32Index]` 数组初始化为包含三个 `'0'`。

- 20. 使用 `I2CMasterSlaveAddrSet()` API 函数设置主机在发送或接收开始时要发送的从机地址。此函数使用三个参数；第一个是 I2C 模式的基地址，第二个是从机地址，第三个是布尔值。如果为 `true`，主机发起从从机读取操作。

- 21. 使用 `I2CMasterControl()` API 函数定义数据接收状态。此函数使用两个参数；第一个是 `I2C0_BASE`，第二个是用于指示数据接收状态的宏 `I2C_MASTER_CMD_SINGLE_RECEIVE`。

- 22. 使用 `while()` 循环监控并等待命令发送出去并已被从机接收。循环条件可以是 API 函数 `I2CSlaveStatus(I2C0_BASE)` 与宏 `I2C_SLAVE_ACT_TREQ` 之间的按位与运算。该宏表示 I2C 主机已请求 I2C 从机模块发送数据。如果此按位与结果为 `false`，表示从机尚未接收到来自主机的此请求，`while()` 循环将继续等待，直到从此按位与运算获得 `true`，这表示从机已接收到来自主机的此数据接收请求。

- 23. 然后可以使用 `for()` 循环检索从从机发送的三个字符。局部变量 `ui32Index` 可用作此 `for()` 循环的循环计数器。

- 24. 在 `for()` 循环内部，调用 `I2CSlaveDataPut()` API 函数将要发送的字符放到从机 SDA 线上。此函数使用两个参数。第一个是 `I2C0_BASE`，第二个是要发送的数据，可以使用局部变量数组 `pui32DataTx[ui32Index]`。

- 25. 使用 `I2CMasterControl()` API 函数定义数据接收状态。此函数使用两个参数；第一个是 `I2C0_BASE`，第二个是用于指示数据接收状态的宏 `I2C_MASTER_CMD_SINGLE_RECEIVE`。

- 26. 使用 `while()` 循环监控并等待主机已接收的字符。循环条件可以是 `I2CSlaveStatus(I2C0_BASE)` 与宏 `I2C_SLAVE_ACT_TREQ` 之间的按位与运算。该宏表示 I2C 主机已请求 I2C 从机模块发送数据。如果此按位与结果为 `false`，表示字符尚未被主机接收，`while()` 循环将继续等待，直到从此按位与运算获得 `true`，这表示字符已被主机接收。

- 27. 然后可以使用局部变量数组 `pui32DataRx[ui32Index]` 通过调用 `I2CMasterDataGet()` API 函数接收字符。此函数返回 32 位数据，因此应使用 `(char)` 转换器将其转换为 char 数据。

- 28. 最后在 `for()` 循环外部，留一个无限 `while()` 循环以保持项目运行，从而使我们可以分别通过 `pui32DataTx[]` 和 `pui32DataRx[]` 数组检查发送和接收的字符。

## 8.5.5 设置构建和运行项目的环境

此设置包含以下三个操作：

- 1. 通过添加包含路径来包含系统头文件。

- 2. 检查并配置项目中使用的正确调试器。

- 3. 将 TivaWare™ Peripheral Driver Library 添加到项目中。

执行以下操作以在项目中包含头文件路径：

- 转到 Project|Options for Target 'Target 1' 菜单项。然后单击 C/C++ 选项卡。

- 转到 Include Paths 框并浏览到我们头文件所在的文件夹，即 `C:\ti\TivaWare_C_Series-2.0.1.11577`。选择此文件夹并单击 OK 按钮。

执行以下操作以选择正确的调试器驱动程序：

- 转到 Project|Options for Target 'Target 1' 菜单项以打开 Options 向导。

- 在打开的 Options 向导中，单击 Debug 选项卡。

- 确保 Use: 框中显示的调试器是 Stellaris ICDI。否则，可以单击下拉箭头从列表中选择此调试器。

执行以下操作将 TivaWare™ 驱动程序库添加到项目中：

- 转到 Project 窗格，右键单击 Source Group 1 项，并选择 Add Existing Files to Group 'Source Group 1' 菜单项。

- 浏览到库文件所在的文件夹，即：`C:\ti\TivaWare_C-Series-2.0.1.11577\driverlib\romdk`。然后选择库文件 `driverLib.lib` 并单击 Add 按钮。单击 Close 按钮完成此步骤。

## 8.5.6 演示您的程序

执行以下操作以运行程序并检查运行结果：

- 转到 Flash/Download 菜单项将程序下载到闪存 ROM。

- 转到 Debug|Start/Stop Debug Session 菜单项开始调试程序。单击 32-KB 内存大小限制消息框上的 OK 按钮以继续。

- 然后转到 Debug|Run 菜单项运行程序。

- 转到 Debug|Stop 菜单项伪停止项目。

现在打开 Call Stack + Locals 窗口并展开接收数组 `pui32DataRx[]`。您可以发现主机发送的三个字符 `I`、`2` 和 `C` 已被从机接收并显示在此数组中，如图 8.75 所示。

基于这些结果，尝试回答以下问题：

- 为什么需要使用无限 `while()` 循环来保持项目运行？如果没有此循环会发生什么？

- 指令 `HWREG(I2C0_BASE + I2C_O_MCR) |= 0x01;` 的功能是什么？为什么需要使用此 `HWREG()` 宏？如果没有此宏，我们是否只能使用 TivaWare™ Peripheral Driver Library 提供的那些 API 函数来访问 I2C0 MCR 寄存器？

- 是否有其他方法访问 I2C0 MCR 寄存器？

- 您从这个项目中学到了什么？

![](img/29c1e26d256d271a32813b5132218e81_719_0.png)

图 8.75. 项目 Lab8_S 的运行内存。（经 ARM® Limited 许可复制。版权所有 © ARM Limited。）

