

数据类型。表 25.1 至 25.19 列出了数据类型、成员变量以及需要同时写入和读取模型文本（"*.txt"）文件的数据的简要描述；为方便起见，它们按数据类型列出。DiagramEng 项目中类型为 CPoint 的变量在此以笛卡尔分量整数形式编写。表 25.1 至 25.19 中的一些变量出于一个或多个原因未被显式保存：
- 它们不是由用户通过对话框参数输入窗口设置的，
- 它们具有用于对象重建的默认静态值，
- 它们是动态确定的，
- 它们是不同数据类型中现有成员数据的等效重复项，
- 它们表示包含对象，其显式数据由相应的包含类保存，或
- 它们可能通过替代方法保存，例如，COutputBlock 类将提供一种特殊机制，将输出数据直接保存到单独的数据文件中。

## 25.2.1 CSystemModel 数据

CSystemModel 类包括基于数值方法的数据，如表 25.1 所示，还包括基于主模型的列表：指向 CBlock 的指针列表，"list<CBlock*> m_lstBlock"，以及指向 CConnection 的指针，"list<CConnection*> m_lstConnection"。整数数据和列表本身不会直接保存，而是通过迭代来访问并写出基于块和基于连接的数据。

| 数据类型 | 成员变量 | 描述 |
| :--- | :--- | :--- |
| int | m_JModelStatusFlag | 模型状态标志 |
| int | m_nOutputBlocks | 模型输出块数量 |
| int | m_nSourceBlocks | 模型源块数量 |
| int | m_nSourceLoopTours | 源到循环重复块的巡回次数 |
| int | m_nSourceOutputTours | 源到输出块的巡回次数 |
| double | m_dATOL | 绝对误差容差参数 |
| double | m_dRTOL | 相对误差容差参数 |
| double | m_dTimeStart | 仿真开始时间 |
| double | m_dTimeStepSize | 时间步长大小 |
| double | m_dTimeStop | 仿真停止时间 |
| CString | m_strIntegrationMethod | 积分方法：Euler, Runge-Kutta |
| CString | m_strModelName | 当前系统模型名称 |
| CString | m_strTimeStepType | 时间步长类型：固定步长或可变步长 |
| CString | m_strWarning | 诊断警告消息 |
| list<int>* | m_lstSourceLoopTour | 源循环块巡回数组列表 |
| list<int>* | m_lstSourceOutputTour | 源输出块巡回数组列表 |
| list<CBlock*>* | m_lstBlock | 块列表 |
| list<CConnection*>* | m_lstConnection | 连接列表 |
| list<CConnection*>* | m_lstConnectionError | 断开连接列表 |

## 25.2.2 CBlock 数据

基础 CBlock 类包含可能保存的所有派生块特有的数据，如表 25.2 所示。指向 CPort 的指针向量，"vector<CPort*> m_vecInputPorts" 和 "vector<CPort*> m_vecOutputPorts"，不会直接保存，而是通过迭代来访问基于 CPort 的数据。包含的 CBlockShape 对象 "m_BlockShape" 也不会直接保存，而是被访问以提取与块相关的几何信息。指向父系统模型的指针 "m_pParentSystemModel" 不需要保存，而指向包含子系统的指针 "m_pSubSystemModel" 目前未使用，因为子系统功能在此阶段尚未添加到项目中，稍后将添加。用于绘制块的整数成员 "m_iPenColor" 和 "m_iPenWidth" 不需要序列化，因为它们是内部数据成员且不会被用户更改。只有块位置 "m_ptBlockPosition" 和名称 "m_strBlockName" 需要保存。

| 数据类型 | 成员变量 | 描述 |
| :--- | :--- | :--- |
| int | m_ptBlockPosition.x | 块质心 x 坐标 |
| int | m_ptBlockPosition.y | 块质心 y 坐标 |
| int | m_iPenColor | 用于绘制块的笔颜色 |
| int | m_iPenWidth | 用于绘制块的笔宽度 |
| CBlockShape | m_BlockShape | 包含的块形状成员对象 |
| CString | m_strBlockName | 块名称 |
| CSystemModel* | m_pParentSystemModel | 指向父系统模型的指针 |
| CSystemModel* | m_pSubSystemModel | 指向包含的子系统模型的指针 |
| vector<CPort*> | m_vecInputPorts | 块输入端口向量 |
| vector<CPort*> | m_vecOutputPorts | 块输出端口向量 |

## 25.2.3 CBlockShape 数据

包含在 CBlock 类中的 CBlockShape 对象 "m_BlockShape" 保留了有关所有块形状的几何信息，包括其尺寸和基于枚举类型的数据，如表 25.3 所示。

| 数据类型 | 成员变量 | 描述 |
| :--- | :--- | :--- |
| double | m_dBlockHeight | 块高度 |
| double | m_dBlockWidth | 块宽度 |
| EBlockDirection | m_eBlockDirection | 块方向：左、右、上、下 |
| EBlockShape | m_eBlockShape | 块形状：椭圆、矩形、三角形 |

## 25.2.4 CPort 数据

CBlock 类有两个指向 CPort 的指针向量，即输入和输出端口的向量。每个 CPort 对象都有表 25.4 中指定的数据，包括端口位置、名称及其方向。大多数块只有一个输入端口和一个输出端口，重建时通常可以使用默认值。但是，Divide 和 Sum 块可能带有不同符号的可变数量的输入端口。因此，相关的 CPort 类成员数据（包括端口名称 "m_strPortName"、可用于计算端口位置的端口位置角度 "m_dPortPositionAngle" 以及端口箭头方向 "m_ePortArrowDirection"）需要序列化。CPort 类的成员变量 "m_rRefToBlock" 是序列化中唯一不需要的变量：它在 CPort 对象构造时使用，是派生 CBlock 对象的引用或别名。

### 表 25.4
### CPort 序列化数据：数据类型、成员变量和描述

| 数据类型 | 成员变量 | 描述 |
|---|---|---|
| int | m_ptPosition.x | 端口位置 x 坐标 |
| int | m_ptPosition.y | 端口位置 y 坐标 |
| int | m_ptSignPosition.x | 端口符号位置 x 坐标 |
| int | m_ptSignPosition.y | 端口符号位置 y 坐标 |
| double | m_dPortPositionAngle | 定义端口位置的角度 |
| CBlock | &m_rRefToBlock | 对父块的引用 |
| CString | m_strPortName | 反映端口符号的端口名称 |
| EPortArrowDirection | m_ePortArrowDirection | 端口箭头方向：左、右、上、下 |

## 25.2.5 CConnection 数据

CSystemModel 类具有一个指向 CConnection 的指针列表，用于连接块并保存可供其他连接附加的弯点/分支点。弯点本身保存在 CPoint 对象列表 "m_lstBendPoints" 中，并保存其 x 和 y CPoint 坐标。引用源端口 "m_pRefFromPort"、引用目标端口 "m_pRefToPort" 和引用源点 "m_pRefFromPoint"（保存其各自数据类型的地址）不需要保存，因为这些值是在将连接端点捕捉到端口或弯点后分配的。CConnection 类中包含的 CSignal "m_pSignal" 数据是通过仿真计算的数值数据，不需要显式写入或读取文件；如果用户希望，Output 块将提供一种直接保存任何输出数据的机制。需要写入和读取文件的整数和 CPoint 数据如表 25.5 所示。

## 25.2.6 CSignal 数据

CConnection 对象持有的 CSignal 数据如表 25.6 所示，包括数据矩阵、其大小和有效性。CSignal 数据可以由 Output 块直接记录，但否则不会保存。

### 表 25.5
### CConnection 序列化数据：数据类型、成员变量和描述

| 数据类型 | 成员变量 | 描述 |
|---|---|---|
| int | m_ptHead.x | 头点 x 坐标 |
| int | m_ptHead.y | 头点 y 坐标 |
| int | m_ptTail.x | 尾点 x 坐标 |
| int | m_ptTail.y | 尾点 y 坐标 |
| CPoint* | m_pRefFromPoint | 可绘制连接的起始点 |
| CPort* | m_pRefFromPort | 连接发出的端口 |
| CPort* | m_pRefToPort | 连接附加的端口 |
| CSignal* | m_pSignal | 包含连接数据的信号对象 |
| list<CPoint> | m_lstBendPoints | 连接弯点列表 |

