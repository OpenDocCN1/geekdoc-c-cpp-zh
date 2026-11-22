

```c
int GetLookup(double error, double error_rate)
{
int u;
if (error < E_LN)
{
if (error_rate < ER_LN) { u = MLT[0][0]; }
else if (error_rate < ER_SN && error_rate >= ER_LN) { u = MLT[0][1]; }
else if (error_rate < ER_ZE && error_rate >= ER_SN) { u = MLT[0][2]; }
else if (error_rate < ER_SP && error_rate >= ER_ZE) { u = MLT[0][3]; }
else if (error_rate < ER_LP && error_rate >= ER_SP) { u = MLT[0][4]; }
}
else if (error < E_SN && error >= E_LN)
{
if (error_rate < ER_LN) { u = MLT[1][0]; }
else if (error_rate < ER_SN && error_rate >= ER_LN) { u = MLT[1][1]; }
else if (error_rate < ER_ZE && error_rate >= ER_SN) { u = MLT[1][2]; }
else if (error_rate < ER_SP && error_rate >= ER_ZE) { u = MLT[1][3]; }
else if (error_rate < ER_LP && error_rate >= ER_SP) { u = MLT[1][4]; }
}
else if (error < E_ZE && error >= E_SN)
{
if (error_rate < ER_LN) { u = MLT[2][0]; }
else if (error_rate < ER_SN && error_rate >= ER_LN) { u = MLT[2][1]; }
else if (error_rate < ER_ZE && error_rate >= ER_SN) { u = MLT[2][2]; }
else if (error_rate < ER_SP && error_rate >= ER_ZE) { u = MLT[2][3]; }
else if (error_rate < ER_LP && error_rate >= ER_SP) { u = MLT[2][4]; }
}
else if (error < E_SP && error >= E_ZE)
{
if (error_rate < ER_LN) { u = MLT[3][0]; }
else if (error_rate < ER_SN && error_rate >= ER_LN) { u = MLT[3][1]; }
else if (error_rate < ER_ZE && error_rate >= ER_SN) { u = MLT[3][2]; }
else if (error_rate < ER_SP && error_rate >= ER_ZE) { u = MLT[3][3]; }
else if (error_rate < ER_LP && error_rate >= ER_SP) { u = MLT[3][4]; }
}
else if (error < E_LP && error >= E_SP)
{
if (error_rate < ER_LN) { u = MLT[4][0]; }
else if (error_rate < ER_SN && error_rate >= ER_LN) { u = MLT[4][1]; }
else if (error_rate < ER_ZE && error_rate >= ER_SN) { u = MLT[4][2]; }
else if (error_rate < ER_SP && error_rate >= ER_ZE) { u = MLT[4][3]; }
else if (error_rate < ER_LP && error_rate >= ER_SP) { u = MLT[4][4]; }
}
return u;
}
```

图 10.61. 函数 GetLookup() 的详细代码。

- 2. 返回变量 u 在第 3 行声明。

- 3. 我们总共有 25 个控制输出，位于一个 5 x 5 的查找表中。为了从查找表中识别并选择所需的控制输出，我们需要使用反馈速度误差和误差率作为输入。换句话说，我们需要根据头文件 Fuzzy-Control.h 中定义的不同误差和误差率范围进行此选择，这些范围是根据表 10.26 中定义的误差和误差率范围确定的。因此，使用一系列 if 和 else if 选择结构来完成此选择工作。

- 4. 我们通过将误差范围划分为 5 个段来进行此选择，并根据每个误差段内的误差率范围执行 5 个子选择。从第 4 行开始，第一个误差段是：如果误差小于 E_LN，我们继续在第 6~10 行检查 5 个误差率范围，即 <ER_LN、ER_LN~ER_SN、ER_SN~ER_ZE、ER_ZE~ER_SP、ER_SP~ER_LP。根据每个误差率范围，可以通过查找表 MLT[0 , n] 中的相关元素识别出相应的控制输出，并将其赋值给返回变量 u。

- 5. 第二个误差段 error < E_SN && error >= E_LN 从第 12 行开始。如果速度误差在此范围内，将执行 5 个子选择来检查与上一个误差段内相同的 5 个误差率范围，以分别在第 14~18 行从查找表中选择相应的控制输出 MLT[1 , n]。

- 6. 以类似的方式，可以执行以下三个误差段及相关的 5 个子选择，以选择相应的控制输出 MLT[2 , n]、MLT[3 , n] 和 MLT[4 , n]，并将其分别在第 22~26 行、30~34 行和 38~42 行赋值给返回变量 u。

- 7. 最后，存储在返回变量 u 中的已识别控制输出在第 44 行返回到主程序。

需要注意的是电机旋转方向以及我们在程序中定义的方向。在本项目中，我们将电机正向旋转方向定义为顺时针（Clockwise，CW），查找表中定义的隶属函数和控制输出基于此定义。如果您发现方向相反或仿真结果为负，则需要在程序中更改方向以重新定义此方向。此外，隶属函数输入定义（例如 LN、SN、SP 和 LP）的极性需要反转。

## 10.5.5.3 构建和运行项目的环境设置

在运行此项目以测试模糊逻辑控制器之前，需要设置以下环境：

- • 将本项目中使用的所有系统头文件路径添加到“Project/Options for Target ‘Target 1’”菜单项的 C/C++ 选项卡下的 Include Paths 框中。正确路径应为 C:\ti\TivaWare_C_Series-2.0.1.11577。

![](img/29c1e26d256d271a32813b5132218e81_931_0.png)

图 10.62. 模糊逻辑控制系统的阶跃响应。（经 MathWorks, Inc. 许可转载）

- • 在“Project->Options for Target 'Target 1'”菜单项的 Debug 选项卡中选择正确的调试器 Stellaris ICDI。

- • 将 TivaWare™ Peripheral Driver Library driverlib.lib 文件添加到项目中。该库文件位于 C:\ti\TivaWare_C_Series-2.0.1.11577\driverlib\rvmdk。通过在“项目”窗格中右键单击“源代码组 1”并选择“添加现有文件...”项，可以将此库文件添加到项目中。

现在运行项目以测试我们直流电机闭环控制系统的模糊逻辑控制器。您会发现电机是周期性旋转和停止的。该模糊逻辑控制系统的阶跃响应如图 10.62 所示，该图是基于从 QEIO 模块获取的电机输出速度反馈值 motor[] 绘制的。

## 10.6 模拟比较器

一般来说，模拟比较器为比较器的两个模拟输入（Vin+ 和 Vin–）提供比较功能。模拟比较器的输出 Vout 是一个数字或逻辑信号，具有以下两个可能值：

- • 如果 Vin+ > Vin–，则 Vout=1

- • 如果 Vin+ < Vin–，则 Vout=0

在 TM4C123GH6PM MCU 系统中，提供了两个模拟比较器模块 ACMP0 和 ACMP1，以使用户能够执行比较：

- • 一个外部模拟输入与另一个外部模拟输入之间。

- • 一个外部模拟输入与内部可编程电压参考之间。

- • 一个外部模拟输入与单独或共享的外部参考电压之间。

由于 TM4C123GH6PM MCU 系统中提供了两个模拟比较器模块，两个模拟输入对 Vin0– 和 Vin0+、Vin1– 和 Vin1+ 可以分别映射到 C0– 和 C0+、C1– 和 C1+。这两个模块的相应输出为 C0o 和 C1o。

### 10.6.1 模拟比较器架构和功能框图

图 10.63 显示了 TM4C123GH6PM MCU 系统中应用的模拟比较器（AC）的架构和功能框图。

从图 10.63 可以看出，两个模拟比较器模块 ACMP0 和 ACMP1 是相同的，它们由三个主要部分组成：AC 控制/状态、AC 电压参考和 AC 中断控制。每个部分由相应的寄存器组成。让我们仔细看看这些寄存器，看看它们可以为这些模块提供什么样的控制功能。

### 10.6.2 模拟比较器模块中使用的控制寄存器

由于两个模块相似，让我们以模块 0 或 ACMP0 为例来说明这些寄存器。

![](img/29c1e26d256d271a32813b5132218e81_933_0.png)

图 10.63. 模拟比较器模块的架构和功能框图。（经德州仪器公司 Texas Instruments Incorporated 许可转载）

控制/状态组包含两个寄存器：模拟比较器控制寄存器（ACCTL0）和模拟比较器状态寄存器（ACSTAT0）。ACCTL0 寄存器主要用于配置比较器的输入和输出，ACSTAT0 寄存器用于指定比较器的输出值。

ACCTL0 寄存器的位图和位字段如图 10.64 所示。该寄存器的位功能如表 10.27 所示。

从表 10.27 可以看出，对于两个模拟比较器模块，负模拟输入 Vin- 是固定的，并且始终连接到负模拟输入。但是，正模拟输入 Vin+ 可以修改为连接到不同的输入源，例如 C1+、C0+ 或内部电压参考。

还可以从表 10.27 中看出，该寄存器中的大多数控制位用于控制与 ADC 相关的事件，例如位 11、7 和 6-5。

模拟比较器状态寄存器（ACSTAT0）是一个 32 位寄存器，但只有一个位（位 0 或 OVAL 位）用于指定比较器的输出值。该位的值为 0 表示比较结果为 Vin- > Vin+。否则，如果该位为 1，则比较结果为 Vin- < Vin+。

### 10.6.3 模拟比较器模块中使用的电压参考寄存器

ACMP 电压参考组只包含一个寄存器，即模拟比较器参考电压控制寄存器（ACREFCTL）。

### 模拟比较器控制 0 寄存器（ACCTL0）

| 15-12 | 11-10 | 9-8 | 7 | 6-5 | 4 | 3-2 | 1 | 0 |
|---|---|---|---|---|---|---|---|---|
| 保留位 31 - 12 | TOEN | ASRCP | TSLVAL | TSEN | ISLVAL | ISEN | CINV | |
| RW | RW | RW | RO | RW | RW | RW | RW | RO |

图 10.64. ACCTL0 寄存器的位图和位字段。

