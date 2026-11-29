

```
m_UpDown.SetValue(88);
}
```

要获取 UpDown 控件的值，请调用其 GetValue() 方法。

使用 UpDown 控件时，单击其按钮之一，其值将增加或减少 1。如果需要不同的增量值，请使用 Increment 编辑框进行指定。

![](img/8d750926e7c1e0d6ded8725292a4384d_540_0.png)

要以编程方式设置增量值，请调用 SetIncrement() 方法。示例如下：

```
void CDlgSpin::OnConfigureUpDown()
{
    // TODO: Add your control notification handler code here
    m_UpDown.SetMin(12);
    m_UpDown.SetMax(250);
    m_UpDown.SetValue(88);
    m_UpDown.SetIncrement(5);
}
```

要了解 UpDown 控件正在使用的增量值，请调用其 GetIncrement() 方法。

## 实用学习：使用 UpDown 控件

- 1. 在对话框中间右键单击，然后单击“插入 ActiveX 控件”

![](img/8d750926e7c1e0d6ded8725292a4384d_541_0.png)

- 2. 单击“确定”

- 3. 将新控件定位到“Number of CDs”编辑框的右侧并调整其大小：

![](img/8d750926e7c1e0d6ded8725292a4384d_541_1.png)

- 4. 使用“属性”窗口，将其 ID 更改为 IDC_QUANTITY

- 5. 将 Min 编辑框的值设置为 1，将 Max 编辑框的值设置为 5000

- 6. 向 UpDown 控件添加变量。您可能会收到一个消息框，通知您需要将控件插入到项目中：

![](img/8d750926e7c1e0d6ded8725292a4384d_541_2.png)

单击“确定”。

![](img/8d750926e7c1e0d6ded8725292a4384d_542_0.png)

再次单击“确定”

将变量名设置为 m_Quantity

![](img/8d750926e7c1e0d6ded8725292a4384d_542_1.png)

- 7. 单击两次“确定”

- 8. 在“类视图”中，展开 CUpDown 并双击它以显示其源代码

## 17.2.3 UpDown 控件事件

UpDown 控件区分其按钮组件。例如，当用户单击向上箭头按钮时，控件会触发 UpClick() 事件。另一方面，当用户单击向下箭头按钮时，控件会发送 DownClick() 事件。这些事件允许您（如果需要）分别处理每个事件。

如果您更关心 UpDown 控件的值，当用户单击其任一按钮时，控件的值会发生变化。一旦控件的值被修改，它就会触发 Change() 事件。

UpDown 控件提供与鼠标相关的附加事件。当鼠标移过此控件时，会触发 MouseMove() 事件。如果用户在控件上按下鼠标按钮，会触发 MouseDown() 事件。当用户释放鼠标按钮时，会触发 MouseUp() 事件。

## 实用学习：配置 UpDown 控件

- 1. 如果您使用的是 MSVC 6，请显示 ClassWizard 和“消息映射”属性页。单击 IDC_QUANTITY。在“消息”部分，双击 Change，单击“确定”，然后单击“编辑代码”。如果您使用的是 MSVC 7，请显示对话框并单击 UpDown 控件。在“属性”窗口中，单击“控件事件”按钮 ![icon]，单击 Change 组合框的箭头，然后选择列表中的唯一项。

- 2. 按如下方式实现该事件：

```
void CCDPublisherDlg::OnChangeQuantity()
{
    // TODO: Add your control notification handler code here
    int Quantity;
    double UnitPrice, TotalPrice;

    Quantity = m_Quantity.GetValue();

    if( Quantity < 20 )
        UnitPrice = 20;
    else if( Quantity < 50 )
        UnitPrice = 15;
    else if( Quantity < 100 )
        UnitPrice = 12;
    else if( Quantity < 500 )
        UnitPrice = 8;
    else
        UnitPrice = 5;

    TotalPrice = Quantity * UnitPrice;

    m_EditQuantity.Format("%d", Quantity);
    m_UnitPrice.Format("$%2.f", UnitPrice);
    m_TotalPrice.Format("$%2.f", TotalPrice);

    UpdateData(FALSE);
}
```

- 3. 测试应用程序

![](img/8d750926e7c1e0d6ded8725292a4384d_544_0.png)

- 4. 关闭它并返回到 MSVC

## 17.3 滑块控件

### 17.3.1 概述

滑块是一种 Windows 控件，配备一个小条（也称为拇指），沿可见线滑动。滑块有两种类型：水平和垂直。

![](img/8d750926e7c1e0d6ded8725292a4384d_544_1.png)

要使用滑块控件，用户可以向两个方向之一拖动拇指。如果滑块是水平的，用户可以将拇指向左或向右拖动。垂直滑块的拇指可以向上或向下拖动。这会改变拇指的位置。用户还可以单击线上的所需位置，将拇指放置在所需位置。或者，当滑块获得焦点时，用户还可以使用键盘的方向键移动拇指。

滑块配置了一组从最小值到最大值的值。因此，用户可以在该范围内进行选择。可选地，滑块可以配备称为刻度的小指示器：

![](img/8d750926e7c1e0d6ded8725292a4384d_545_0.png)

刻度可以直观地引导用户了解拇指标记的可用位置。滑块可用于让用户指定符合范围的值。当配备刻度时，滑块可用于控制用户在范围内可以选择的精确值，防止用户设置任意所需值。

## 实用学习：介绍滑块

- 1. 启动一个名为 CarInventory1 的新基于对话框的应用程序，不带 About Box，并将对话框标题设置为 Car Inventory

- 2. 按如下方式重新设计 IDR_MAINFRAME 图标：

![](img/8d750926e7c1e0d6ded8725292a4384d_545_1.png)

![](img/8d750926e7c1e0d6ded8725292a4384d_545_2.png)

- 3. 删除 TODO 行和“确定”按钮

- 4. 将“取消”按钮的标题更改为“关闭”

- 5. 将“关闭”按钮移动到对话框的右下角部分

- 6. 在主菜单上，单击“插入” -> “资源”或“项目” -> “添加资源...”

- 7. 在“添加资源”对话框中，单击“导入...”

- 8. 从随本书附带的资源中，找到 Cars 文件夹，单击 Civic，然后单击“打开”

- 9. 将新位图的 ID 更改为 IDB_CIVIC

- 10. 以同样的方式，导入 Elantra、Escape、Escort、Focus、GrandMarquis、Mystique、Navigator、Sentra 和 Sepia

- 11. 分别将它们的 ID 更改为 IDB_ELANTRA、IDB_ESCAPE、IDB_ESCORT、IDB_FOCUS、IDB_MARQUIS、IDB_MYSTIQUE、IDB_NAVIGATOR、IDB_SENTRA 和 IDB_SEPHIA

- 12. 在对话框中间侧添加一个“图片”控件，并将其 ID 更改为 IDC_PREVIEW

- 13. 将其类型设置为 Bitmap，并将其位图设置为 IDB_CIVIC

- 14. 为图片控件添加控件变量，并将其命名为 m_Picture

- 15. 按如下方式完成对话框设计：

![](img/8d750926e7c1e0d6ded8725292a4384d_546_0.png)

- 16. 从上到下将编辑框的 ID 设置为 IDC_MAKE、IDC_MODEL、IDC_YEAR 和 IDC_DOORS

- 17. 为每个编辑框添加一个值控件，并分别将其命名为 m_Make、m_Model、m_Year 和 m_Doors

- 18. 为了存储对话框上控件的值，在对话框的头文件中，创建一个名为 CListOfCars 的结构体，并在对话框类中为其声明一个私有数组，如下所示：

```
// CarInventory1Dlg.h : header file
//
#pragma once
// A class for each car
struct CListOfCars
{
    CString Make;
    CString Model;
    UINT CarYear;
    UINT Doors;
    UINT CarPicture;
};
// CCarInventory1Dlg dialog
class CCarInventory1Dlg : public CDialog
{
// Construction
public:
    CCarInventory1Dlg(CWnd* pParent = NULL);   // standard constructor
// Dialog Data
enum { IDD = IDD_CARINVENTORY1_DIALOG };

protected:
virtual void DoDataExchange(CDataExchange* pDX); // DDX/DDV support
// Implementation
protected:
HICON m_hIcon;
// Generated message map functions
virtual BOOL OnInitDialog();
afx_msg void OnPaint();
afx_msg HCURSOR OnQueryDragIcon();
DECLARE_MESSAGE_MAP()
private:
CListOfCars Car[10];
};
```

- 19. 要初始化数组，请在 OnInitDialog 事件中键入以下内容：

```
BOOL CCarInventory1Dlg::OnInitDialog()
{
CDialog::OnInitDialog();

// Set the icon for this dialog. The framework does this automatically
// when the application's main window is not a dialog
SetIcon(m_hIcon, TRUE); // Set big icon
SetIcon(m_hIcon, FALSE); // Set small icon

// TODO: Add extra initialization here
Car[0].Make = "Honda";
Car[0].Model = "Civic";
Car[0].CarYear = 1998;
Car[0].Doors = 4;
Car[0].CarPicture = IDB_CIVIC;

Car[1].Make = "Hyundai";
Car[1].Model = "Elantra";
Car[1].CarYear = 1996;
Car[1].Doors = 4;
Car[1].CarPicture = IDB_ELANTRA;

Car[2].Make = "Ford";
Car[2].Model = "Escape";
Car[2].CarYear = 2003;
Car[2].Doors = 5;
Car[2].CarPicture = IDB_ESCAPE;

Car[3].Make = "Ford";
Car[3].Model = "Escort";
Car[3].CarYear = 1997;
Car[3].Doors = 2;
Car[3].CarPicture = IDB_ESCORT;

Car[4].Make = "Mercury";
Car[4].Model = "Grand Marquis";
Car[4].CarYear = 2001;
Car[4].Doors = 4;
```

