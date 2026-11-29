
6. 打开 Windows 资源管理器或我的电脑。找到包含 MomentOfInertia 项目的文件夹

7. 选中并复制 MomentOfInertia.dll 和 MomentOfInertia.lib 两个文件

![](img/8d750926e7c1e0d6ded8725292a4384d_722_0.png)

8. 找到包含当前新项目的文件夹，然后粘贴 dll 和 lib 文件：

![](img/8d750926e7c1e0d6ded8725292a4384d_722_1.png)

9. 返回 MSVC，在主菜单上单击“项目 -> 添加现有项...”

10. 在“添加现有项”对话框中，将“文件类型”更改为“所有文件”

11. 在文件列表中，单击 MomentOfInertia.lib

![](img/8d750926e7c1e0d6ded8725292a4384d_723_0.png)

- 12. 单击“打开”

- 13. 删除对话框上的 TODO 行。添加一个新按钮。将其标题更改为 MOI Test

- 14. 双击新按钮以启动其 BN_CLICKED 消息

- 15. 按如下方式实现：

```
// MOITestDlg.cpp : implementation file
//
#include "stdafx.h"
#include "MOITest.h"
#include "MOITestDlg.h"
#include ".\moi testdlg.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#endif

// Calculation of the moment of inertia
// Rectangle
extern "C" __declspec(dllimport)double MOIRectangle(double b, double h);
// Semi-Circle
extern "C" __declspec(dllimport)double MOISemiCircle(double r);
// Triangle
extern "C" __declspec(dllimport)double MOITriangle(double b, double h, int);
// CMOITestDlg dialog

CMOITestDlg::CMOITestDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMOITestDlg::IDD, pParent)
{
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CMOITestDlg::OnBnClickedButton1()
{
	// TODO: Add your control notification handler code here
	double MOI = MOIRectangle(3.25, 2.65);
	char Sentence[40];
	sprintf(Sentence, "Moment of Inertia: %.3f", MOI);
	MessageBox(Sentence);
}
```

- 16. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_724_0.png)

- 17. 关闭对话框并返回 MSVC

## 22.5 DLL 模块定义文件

### 22.5.1 定义文件基础

我们提到过，dll 必须提供一种导入其函数并使其可供客户端应用程序使用的方法。我们在上面学习了如何通过在至少一个函数前加上 `__declspec(dllexport)` 修饰符来帮助编译器创建导入库。Microsoft Windows 允许另一种技术。与在函数前加上修饰符不同，您可以改为添加一个称为模块定义文件的另一个对象。

定义文件是扩展名为 `.def` 的文本文件。它必须至少包含两个部分。第一部分由一行组成。它以 LIBRARY 关键字开头，后跟 DLL 的名称。您指定的名称必须与提供给其他应用程序使用的 DLL 的名称相同。第二部分以 EXPORTS 关键字开头，包含将要导出的函数列表。

在以下练习中，我们将创建一个可用于计算惯性矩的 DLL，使用以下插图和公式：

| 形状 | 图示 | 公式 |
| :--- | :--- | :--- |
| 矩形 | [带有 X、Y 轴和 b、h 尺寸的矩形图] | \( I_x = \frac{bh^3}{3} \)<br>\( I_y = \frac{hb^3}{3} \)<br>\( I_{xc} = \frac{bh^3}{12} \)<br>\( I_{yc} = \frac{hb^3}{12} \) |
| 半圆 | [带有半径 R 的半圆图] | \( I_{xc} = 0.110R^4 \)<br>\( I_{yc} = I_x = \frac{\pi R^4}{8} \) |
| 三角形 | [带有底边 b 和高 h 的三角形图] | \( I_{xc} = \frac{bh^3}{36} \)<br>\( I_x = \frac{bh^3}{12} \) |

### 实践学习：创建定义 DLL

- 1. 若要启动新应用程序，请打开“新建项目”对话框，并在“项目类型”列表中单击 Visual C++ 项目

- 2. 在“模板”列表中，单击 Win32 项目。在“名称”框中，键入 MomentInertia 并按 Enter

- 3. 在 Win32 应用程序向导中，单击“应用程序设置”。单击 DLL 单选按钮，然后单击“完成”

- 4. 若要添加头文件，在主菜单上单击“项目 -> 添加新项...”

- 5. 在“添加新项”对话框中，单击“头文件 (.h)”。在“名称”编辑框中，键入 MomentOfInertia 并按 Enter

- 6. 在空文件中，键入以下内容：

```
// MomentOfInertia.cpp : Defines the entry point for the DLL application.
//
#pragma once
```

- 7. 若要添加随附源文件，请显示“添加新项”对话框并选择 C++ 文件 (.cpp)。在“名称”编辑框中，键入 MomentOfInertia 并按 Enter

- 8. 在空文件中，键入以下内容：

```
#include "stdafx.h"
#include "MomentOfInertia.h"

const double PI = 3.14159;

// Rectangle
double MOIRectX(double b, double h)
{
	return b * h * h / 3;
}
double MOIRectY(double b, double h)
{
	return h * b * b / 3;
}
double MOIRectCX(double b, double h)
{
	return b * h * h * h / 12;
}
double MOIRectCY(double b, double h)
{
	return h * b * b * b / 12;
}

// Circle
double MOICircleXC(double r)
{
	return PI * r * r * r * r / 4;
}
double MOICircleYC(double r)
{
	return PI * r * r * r * r / 4;
}

// Semi-Circle
double MOISemiCircleX(double r)
{
    return r * r * r * r * PI / 8;
}
double MOISemiCircleXC(double r)
{
    return 0.110 * r * r * r * r;
}
double MOISemiCircleYC(double r)
{
    return MOISemiCircleX(r);
}

// Triangle
double MOITriangleX(double b, double h, int)
{
    return b * b * h * h / 12;
}
double MOITriangleXC(double b, double h, int)
{
    return b * b * h * h / 36;
}
```

- 9. 若要添加定义文件，请再次显示“添加新项”对话框。在“模板”列表中，单击“模块定义文件 (.def)”

- 10. 在“名称”编辑框中，键入 MomentInertia 并按 Enter

- 11. 按如下方式更改文件：

```
LIBRARY MomentInertia

EXPORTS
MOIRectX
MOIRectY
MOIRectXC
MOIRectYC

MOICircleXC
MOICircleYC

MOISemiCircleX
MOISemiCircleXC
MOISemiCircleYC;

MOITriangleX
MOITriangleXC
```

- 12. 若要创建 DLL，在主菜单上单击“生成 > 生成 MomentInertia”

### 22.5.2 定义文件 DLL 的用法

虽然我们提到过，您可以创建定义文件以获取导入库，但您不必使用它，当然也可以使用。我们上面使用的技术使编译器知道您需要导入库。这意味着您可以利用定义文件的至少两种不同方式（如我们已经指出的，DLL 最困难的方面基于决策，而不是如何创建库）。

再次说明，您可以在 DLL 的客户端应用程序中使用 dll 和 lib 文件，就像我们已经做的那样。如果您不想使用定义文件，则必须为客户端应用程序提供一种机制，以定位包含在您的 DLL 中的函数。这一次，您也可以采用不同的方法来做到这一点。当客户端应用程序想要使用函数时，它可以在将调用该函数的文件中声明该函数。声明作为正常的 C++ 函数声明完成。函数必须按其在 DLL 中出现的方式列出。这就是为什么您应该（老实说，您必须）始终为 DLL 提供文档：其他人或公司不应花费时间来预测或猜测您的 DLL 用途或包含内容。在以下示例中，名为 Number() 的函数从 main() 被调用。该函数仅被声明，但未定义，因为这已在 DLL 中处理：

```
#include <iostream>
using namespace std;

double Number();

int main()
{
    double Nbr = Number();

    cout << "Number: " << Nbr << endl;

    return 0;
}
```

另一种技术是包含包含 DLL 中函数定义的头文件。这意味着，除了 dll 和 lib 文件之外，如果您分发库，还必须分发头文件（前提是您不分发 def 文件，尽管您可以同时分发两者。）

### 实践学习：使用模块定义 DLL

- 1. 若要启动新应用程序，请显示“新建项目”对话框并选择 MFC 应用程序

- 2. 在“名称”编辑框中，键入 MOIDefTest 并按 Enter

- 3. 在 MFC 应用程序向导中，创建基于对话框且没有关于框的应用程序，并将对话框标题设置为“DLL 定义文件测试”

- 4. 单击“完成”

- 5. 打开 Windows 资源管理器或我的电脑。找到包含 MomentInertia 项目的文件夹

- 6. 选中并复制 MomentInertia.dll 和 MomentInertia.lib 两个文件

- 7. 找到包含当前新项目的文件夹，然后粘贴 dll 和 lib 文件

- 8. 返回 MSVC，在主菜单上单击“项目 -> 添加现有项...”

- 9. 在“添加现有项”对话框中，将“文件类型”更改为“所有文件”

- 10. 在文件列表中，单击 MomentInertia.lib

- 11. 单击“打开”

- 12. 删除对话框上的 TODO 行。添加一个新按钮。将其标题更改为 Moment Of Inertia

- 13. 双击新按钮以启动其 BN_CLICKED 消息
