

## 3 构建块

### 3.1 简介

第1章开发的 ControlEng Win32 控制台应用程序涉及以下类层次图（图 3.1）中所示类的简要类声明和定义。对象/类之间的关键关联关系是（1）“泛化”，用于建模类派生的“是一种”关系，由箭头（—）表示法表示；（2）“组合”，用于建模“具有”或“包含”关系，由菱形头（♦）表示法说明。

开发人员可以重新生成并重新运行 ControlEng 应用程序（有关代码请参见附录 A），以查看以下对象的构建（按顺序）：CSystemModel、CBlockShape、CBlock、CPort、CConnection 和 CSignal。现在，ControlEng Win32 控制台应用程序项目材料需要与第2章构建的 DiagramEng Visual C++ [1]（初始 GUI）应用程序合并。

### 3.2 将 Win32 控制台应用程序与 Visual C++ 应用程序合并

要将 ControlEng Win32 控制台应用程序项目与 DiagramEng Visual C++ 应用程序合并，需要执行以下步骤：（1）备份，（2）复制，（3）传输文件，（4）添加文件，（5）添加变量，和（6）显示构建。

步骤 1：首先，备份初始 DiagramEng Visual C++ 应用程序，该应用程序可能位于以下结构的目录中（省略号表示反映开发人员帐户的前置常规结构）：

```
"...\Diagram Eng Project\DiagramEng (Initial GUI)\DiagramEng"
```

步骤 2：现在从以下示例位置复制初始 DiagramEng Visual C++ 应用程序

```
"...\Diagram Eng Project\DiagramEng (Initial GUI)\DiagramEng"
```

到一个新目录，表明 GUI 将在其中插入 ControlEng Win32 控制台应用程序中定义的上述类结构，例如，

```
"...\Diagram Eng Project\DiagramEng (GUI + classes)\DiagramEng"
```

步骤 3：从 ControlEng Win32 控制台应用程序复制源文件和头文件，“Block.h/cpp”、“SystemModel.h/cpp”和“Signal.h/cpp”，该应用程序位于例如以下目录中

```
"...\Diagram Eng Project\DiagramEng (preliminary)\ControlEng"
```

到带有当前 GUI 和待添加类的新 DiagramEng Visual C++ 应用程序的位置

```
"...\Diagram Eng Project\DiagramEng (GUI + classes)\DiagramEng"
```

![](img/6111abe16905abce988c6281cdf49178_83_0.png)

图 3.1 显示关联关系的类层次图：泛化（-->）和组合（*）。

请注意，此处省略了源文件和头文件，“ControlEng.cpp”和“ControlEng.h”，因为它们构成了 ControlEng Win32 控制台应用程序的主线，而该主线将由一个调用 WinMain() 函数的 main() 函数承担，但在 DiagramEng Visual C++ 应用程序的 IDE [1] 中不可见。

步骤 4：将复制粘贴的文件（“Block.h/cpp”、“SystemModel.h/cpp”和“Signal.h/cpp”）添加到 DiagramEng 项目中，方法是首先选择菜单项 Project/Add To Project/Files，然后导航到当前项目目录，该目录例如位于以下位置

> "..\Diagram Eng Project\DiagramEng (GUI + classes)\DiagramEng"

并选择要添加的（最近复制的）文件，即“Block.h/cpp”、“SystemModel.h/cpp”和“Signal.h/cpp”。结果，新 DiagramEng Visual C++ 项目中存在以下文件及其包含的类，如表 3.1 所示。

现在在不声明 CSystemModel 变量的情况下编译代码以检查编译。编译器产生以下错误：

> "unexpected end of file while looking for precompiled header directive".

编译器查找指令：#include “stdafx.h”。如果 #include “stdafx.h” 不存在于新添加的源文件中，请在此指令之前将其添加到文件的最顶部，位于所有其他 #include 语句之前。请参见以下代码摘录作为示例。此编译错误的原因是

### 表 3.1 结合了 ControlEng 文件和类的 DiagramEng 源文件（.cpp）、头文件（.h）和类

| DiagramEng 文件 | DiagramEng 类 |
| :--- | :--- |
| BlockLibDlg.cpp | CBlockLibDlg |
| ChildFrm.cpp/h | CChildFrame |
| DiagramEng.cpp/h | CDiagramEngApp |
| DiagramEng.rc | NA |
| DiagramEngDoc.cpp/h | CDiagramEngDoc |
| DiagramEngView.cpp/h | CDiagramEngView |
| MainFrm.cpp/h | CMainFrame |
| Resource.h | NA |
| StdAfx.cpp/h | NA |
| ControlEng 文件 | ControlEng 类 |
| Block.cpp/h | CBlockShape, CPort, CConstantBlock, CDerivativeBlock, CGainBlock, CIntegratorBlock, CLinearFnBlock, COutputBlock, CSignalGeneratorBlock, CSubsystemBlock, CSubsystemNBlock, CSubsystemOutBlock, CSumBlock, CTransferFnBlock |
| Signal.cpp/h | CSignal, CDoubleSignal, CMatrixSignal, CVectorSignal, CConnection |
| SystemModel.cpp/h | CSystemModel |

这是因为在创建新 Visual C++ 应用程序时，预编译头的包含是通过应用程序向导设置的。但是，Win32 控制台应用程序 ControlEng 不存在应用程序框架，即“Afx”支持。

```
// Title: Block.cpp
// Purpose: Contains all Block related code.
#include "stdafx.h"    // rqd. for precompiled header info.
#include <iostream>
#include <string.h>
#include <vector>
#include <list>
using namespace std;
#include "Block.h"
#include "SystemModel.h"  // rqd. since Block() destr potentially deletes
                          a ptr-to-CSystemModel(m_pSubSystemModel)
```

步骤 5：向 CDiagramEngDoc 类添加一个私有成员变量，指定类型为 CSystemModel，名称为“m_SystemModel”。再次编译代码。有关 <vector> 和 <list> 的错误消息出现。可以通过在适当的源文件和头文件中插入 #include <vector>、#include <list> 和“using namespace std”（以避免使用前缀“std::”）来解决这些问题，如代码摘录（“Block.cpp”）和（“Block.h”）所示。

```
// Title: Block.h
#ifndef BLOCK_H
#define BLOCK_H    // inclusion guard
#include <vector>    // rqd. for vector (below)
using namespace std;
...
#endif
```

步骤 6：现在，要显示通过在 ControlEng Win32 控制台应用程序的控制台窗口中使用“cout”语句打印的对象构建语句，可以在 CSystemModel 构造函数中使用 AfxMessageBox() 调用，如以下代码摘录所示。

```
// Message Box
CString sMsg; // main msg string
CString sMsgTemp; // temp msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.
sMsgTemp.Format( "\n CSystemModel::CSystemModel( \n" );
sMsg += sMsgTemp;
AfxMessageBox( sMsg, nType, nIDhelp );
```

或者，如果更喜欢单行语句，而无需声明其他变量，则可以改用以下内容：AfxMessageBox( "\n CSystemModel::CSystemModel( )\n", MB_OK, 0)。

现在，当代码构建并运行时，将出现一个消息框，指示已构建 CSystemModel 对象，包括其所有包含的成员对象，即 CBlock 指针列表和 CConnection 指针列表。CBlock 包含一个 CBlockShape 对象和一个 CPort 指针向量，CConnection 包含指向 CPort 和 CSignal 的指针，如图 3.1 所示的类关联图所反映。一旦显示构建按预期工作，就可以注释掉 AfxMessageBox() 调用。

### 3.3 修改程序结构以进行块构建

构建块并将其放入块列表的过程涉及四个演进阶段：（1）对现有代码进行初步更改，（2）引入新的 CBlock() 构造函数，（3）将构建的块添加到块列表，以及（4）检查所有对象是否已正确构建。开发人员在执行这些步骤时可能需要耐心实施所需更改：一些更改在过程结束时变得多余，例如，从不带参数的 CBlock() 构造函数进展到带三个参数的构造函数时。所提供的最终代码展示了最终结果，但达到该结果的过程仍然有洞察力且值得探索。

#### 3.3.1 初步更改

需要对现有代码进行的初步更改涉及（1）CSystemModel 类，（2）块构建代码，和（3）CBlock 类。这些更改有时有些繁琐，但最终结果是一个更易于理解和更易于使用的结构。

##### 3.3.1.1 类 CSystemModel

要做的第一个更改涉及 CSystemModel 类。注释掉 CSystemModel() 构造函数中已存在的块构建，只保留以下内容的初始化：“m_strModelName”、“_tstart”和“_tstop”，如下所示。这涉及将字符数组“model_name”更改为 CString 变量“m_strModelName”。

此外，GetName() 成员函数也应更改为带有原型 CString GetModelName(void) const 的常量函数，如下所示，以返回

