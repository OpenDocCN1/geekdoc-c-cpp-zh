

## 12.1.9 为对话框创建类

在创建对话框的资源后，必须创建一个用于处理其分配的类。为此，必须从 CDialog 派生一个类。在对话框类的头文件中，定义一个只有一个名为 IDD 的成员的枚举器，并用对话框的标识符对其进行初始化。因为该标识符在资源头文件中列出，所以必须在使用对话框标识符的文件中包含此资源头文件。

### 实践学习：创建对话框的类

- 1. 要为对话框创建类，请打开先前创建的 Exercise.cpp 并添加以下内容：

```
#include <afxwin.h>
#include "afxdlgs.h>
#include "Resource.h"

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};
class CExerciseDlg : public CDialog
{
public:
    enum { IDD = IDD_EXERCISE_DLG };
};
BOOL CExerciseApp::InitInstance()
{
    return TRUE;
}
CExerciseApp theApp;
```

- 2. 保存所有

## 12.1.10 对话框方法

对话框基于 **CDialog** 类。如上所述，在创建对话框时，可以从 **CDialog** 派生一个类。**CDialog** 类本身提供以下三个构造函数：

```
CDialog();
CDialog(UINT nIDTemplate, CWnd* pParentWnd = NULL);
CDialog(LPCTSTR lpszTemplateName, CWnd* pParentWnd = NULL);
```

默认构造函数 **CDialog()** 可用于声明行为尚未知晓或因某种原因尚未定义的变量。在创建类时，还应至少声明一个默认构造函数。

对话框的标识符（如 IDD_DIALOG1）可用作 **CDialog()** 构造函数的第一个参数 _nIDTemplate_，以便从现有资源创建对话框。

如果使用 Win32 模板创建对话框，请将此模板的名称作为字符串传递给 **CDialog()** 构造函数 _lpszTemplateName_。

在实现默认构造函数时，使用类中声明的 IDD 枚举器初始化父 **CDialog** 构造函数。如果对话框有所有者，请将其指定为 pParentWnd 参数。如果将其设置为 **NULL**，则应用程序将用作对话框的父级。

如果使用对话框类为应用程序动态创建对象，最好也声明并定义析构函数。这将用于销毁此类动态对象。

对话框的大多数其他方法取决于我们尚未审查的情况

### 实践学习：创建对话框

- 1. 为对话框类声明默认构造函数和析构函数，并按如下方式实现：

```
class CExerciseDlg : public CDialog
{
    public:
        enum { IDD = IDD_EXERCISE_DLG };
        CExerciseDlg();
        ~CExerciseDlg();
};

CExerciseDlg::CExerciseDlg()
: CDialog(CExerciseDlg::IDD)
{
}

CExerciseDlg::~CExerciseDlg()
{
}
```

- 2. 在使用新类之前，按如下方式声明其变量：

```
BOOL CExerciseApp::InitInstance()
{
    CExerciseDlg Dlg;
    m_pMainWnd = &Dlg;
    return TRUE;
}
```

- 3. 保存所有

## 12.2 模式对话框

## 12.2.1 基于对话框的应用程序

对话框有两种类型：模式和非模式。模式对话框是指用户必须先关闭它，才能访问同一应用程序中的任何其他带框窗口或对话框。

使用对话框的一个场景是创建以对话框为中心的应用程序。在这种情况下，如果应用程序中没有其他窗口，或者所有其他窗口都依赖于这个中心对话框，则必须将其创建为模式对话框。此类应用程序称为基于对话框的应用程序

创建基于对话框的应用程序有两种主要技术：从头开始或使用 Visual C++ 向导之一。在创建对话框资源并从 CDialog 派生类后，可以声明对话框类的变量。要以模式显示对话框应用程序，可以在 **CWinApp::InitInstance()** 方法中调用 **CDialog::DoModal()** 方法。其语法是：

```
virtual int DoModal();
```

此方法本身仅显示模式对话框，不执行其他操作。我们将学习如何使用此方法来查明用户是如何关闭此类对话框的。

### 实践学习：显示模式对话框

- 1. 要以模式显示对话框，请在 `CWinApp` 派生类的 `InitInstance()` 事件中，使用对话框变量调用 `DoModal()` 方法：

```cpp
#include <afxwin.h>
#include <afxdlgs.h>
#include "resource.h"

class CExerciseApp : public CWinApp
{
public:
    BOOL InitInstance();
};

class CExerciseDlg : public CDialog
{
public:
    enum { IDD = IDD_EXERCISE_DLG };

    CExerciseDlg();
    ~CExerciseDlg();
};

CExerciseDlg::CExerciseDlg()
    : CDialog(CExerciseDlg::IDD)
{
}

CExerciseDlg::~CExerciseDlg()
{
}

BOOL CExerciseApp::InitInstance()
{
    CExerciseDlg Dlg;

    m_pMainWnd = &Dlg;
    Dlg.DoModal();

    return TRUE;
}

CExerciseApp theApp;
```

- 2. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_363_0.png)

- 3. 关闭它并返回到 MSVC

## 12.2.2 基于对话框的应用程序的 MFC 向导

Microsoft Visual C++ 提供了一种更简单的方法来创建主要基于对话框的应用程序。要使用此技术，请启动新项目并指定要创建 MFC 应用程序。在 MFC 应用程序向导中，将应用程序类型设置为“基于对话框”

### 实践学习：使用向导创建基于对话框的应用程序

- 1. 在主菜单上，单击“文件” -> “新建” -> “项目...”
- 2. 在“新建项目”对话框中，在“模板”列表中，单击“MFC 应用程序”
- 3. 将项目名称设置为 ExoDialog2

![](img/8d750926e7c1e0d6ded8725292a4384d_363_1.png)

- 4. 单击“确定”

- 5. 在“MFC 应用程序向导”对话框中，单击“应用程序类型”，然后在右侧单击“基于对话框”单选按钮

![](img/8d750926e7c1e0d6ded8725292a4384d_364_0.png)

- 6. 单击“用户界面功能”，然后单击“关于框”以删除其复选框

- 7. 在“对话框标题”下，选择文本并将其替换为“对话框练习”

![](img/8d750926e7c1e0d6ded8725292a4384d_364_1.png)

- 8. 单击“高级功能”以查看其内容

- 9. 单击“生成的类”

- 10. 在“生成的类”列表中，单击 CExoDialog2App，然后在“类名”中将文本替换为 **CExerciseApp**

- 11. 在“生成的类”列表中，单击 CExoDialog2Dlg
  - 在“类名”中，将名称替换为 **CExerciseDlg**
  - 在“.h 文件”编辑框中，将文件名替换为 **ExerciseDlg.h**
  - 在“.cpp 文件”编辑框中，将文件名替换为 **ExerciseDlg.cpp**
  - 确保“基类”设置为 **CDialog**

![](img/8d750926e7c1e0d6ded8725292a4384d_365_0.png)

- 12. 单击“完成”
- 13. 测试应用程序并返回到 MSVC

## 12.2.3 应用程序中的模式对话框

某些应用程序需要各种对话框来完成其功能。在这种情况下，您可能需要从一个对话框调用另一个对话框并将其显示为模式。以下是一个示例：

![](img/8d750926e7c1e0d6ded8725292a4384d_365_1.png)

WordPad 的“段落”对话框是一个模式对话框：当它显示时，用户无法使用 WordPad 的任何其他部分，除非先关闭此对象

由于对话框是使用类创建的，您必须做的第一件事是包含要调用的对话框的 CDialog 对象的头文件。

要从另一个窗口调用一个对话框，请选择要从中进行调用的事件（或消息）。声明另一个类的变量，并使用 CDialog::DoModal() 方法将其他对象显示为模式对话框。

从基于框架的应用程序的菜单中调用对话框的方式与从对话框中调用它的方式相同。

