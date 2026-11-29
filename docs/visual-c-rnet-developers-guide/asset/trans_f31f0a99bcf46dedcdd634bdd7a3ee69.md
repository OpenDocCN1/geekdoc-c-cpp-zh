

当您首次创建 ActiveX 控件时，我们都会认为不可见的东西是理所当然的。一个*标准属性*是父类默认支持的属性。Visual C++ 允许您在“添加属性”向导对话框的“属性名称”字段中选择标准属性，如图所示。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_167_0.png)

第二种类型是自定义属性。一个*自定义属性*是您在对某个特定类进行子类化时添加到该类中的属性。其中之一是 OnOff 属性，我们将使用它来创建一个开/关控件。我们将在本章后面介绍此过程。下表显示了本示例中将创建的所有属性，并告知它们是自定义实现还是标准实现。

| 属性 | 类型 |
|---|---|
| Caption | 标准 |
| Enabled | 标准 |
| Font | 标准 |
| ModalResult | 自定义 |
| OnOff | 自定义 |
| StdButtonType | 自定义 |

要添加标准属性，请在“添加属性”向导的“属性名称”字段中选择其名称，验证是否已选中“标准”实现类型，然后单击“完成”。现在为本示例程序创建所有标准属性。

我们还需要三个自定义属性：ModalResult、OnOff 和 StdButtonType。要创建这些属性，请将我刚才提到的名称键入“属性名称”字段中。您还需要在“属性类型”字段中选择数据类型。在本例中，ModalResult 和 StdButtonType 属性为 LONG 类型，而 OnOff 为 VARIANT_BOOL 类型。您可以在成员变量实现和 get/set 实现之间进行选择。在本示例中，我们将使用“成员变量”选项。将所有自定义属性添加到示例中。

我们还需要添加一个 Click() 事件。幸运的是，您可以向控件添加一个标准 Click 处理程序。在类视图中右键单击 CPushButtonCtrl，并从上下文菜单中选择“添加 | 添加事件”。您将看到一个“添加事件”向导，如下图所示：

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_168_0.png)

## 定义属性页

现在是时候向默认属性页添加一些功能了。您可以通过双击资源视图的“对话框”文件夹中的 IDD_PROPPAGE_PBUTTON1 来访问它。开发者将属性页用于各种目的——其中大多数与配置相关。

Visual C++ 支持两种标准的属性页大小。小尺寸（ActiveX 控件的默认尺寸）为 250x62。这对于我们的用途来说太小了，因此我们需要将其调整为大属性页尺寸 250x110。创建控件时，请确保使用其中一种尺寸。如果不使用标准尺寸，也不会发生什么不好的事情，但用户会收到警告消息，指出您未使用标准尺寸的属性页。

我们现在要做的是向页面添加一个定义标准按钮类型的方法，如图 6-1 所示。这些是单选按钮。您需要十个。（暂时不必担心如何配置它们；我将在随后的段落中告诉您如何操作。）每个单选按钮都应有不同的 ID，以便您可以检测用户单击的是哪一个（请参阅单选按钮属性对话框的“常规”页上的 ID 字段）。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_168_1.png)

图 6-1：属性页对话框允许用户在开/关按钮之外创建标准按钮类型。

在单选按钮看起来像图 6-1 中的那些之前，您需要对其进行一些细微的更改。首先，为每个按钮的“按钮式”属性选择 True。您还需要将单选按钮放入一个组中，以便在选择新按钮时取消当前选择。要将单选按钮放入组中，请在第一个单选按钮 (IDC_RADIO1) 上将“组”和“Tabstop”属性设置为 True。对所有其他单选按钮仅将“Tabstop”属性设置为 True，否则您会得到十个每组一个按钮的组，而不是一个包含十个按钮的组。Visual C++ 以它看到的第一个选中“组”复选框的按钮作为组的起点。组会按照制表符顺序继续包含每个单选按钮，直到 Visual C++ 看到下一个选中“组”复选框的按钮。

我们还需要在此对话框中对单选按钮执行一项操作。要在单选按钮和 ActiveX 控件之间创建 OLE 连接，必须将其输出分配给一个 OLE 属性。首先在 PButton1PropPage.h 文件中创建一个名为 m_StdButtonType 的公共整数值。您还需要将清单 6-1 中显示的代码（加粗部分）添加到 PButton1PropPage.cpp 文件中。

### 清单 6-1

```
void CPButton1PropPage::DoDataExchange(CDataExchange* pDX)
{
    DDP_Radio(pDX, IDC_RADIO1, m_StdButtonType, _T("StdButtonType")
);
    DDX_Radio(pDX, IDC_RADIO1, m_StdButtonType);
    DDP_PostProcessing(pDX);
}
```

DDP_Radio() 调用将 IDC_RADIO1 组的内容与 StdButtonType 属性同步。DDX_Radio() 调用管理从单选按钮组向 m_StdButtonType 变量传输 int 数据。

我们添加的标准属性之一是 Font 属性。MFC 会自动为您管理许多标准属性。但是，对于 Font 属性，您确实需要做一些额外的工作。在 PButton1Ctrl.cpp 文件中查看，您将看到一组属性页标识符。此列表通常只包含一项，即默认属性页。要为控件添加字体支持，您还需要添加标准 Font 属性页，如清单 6-2 所示。

### 清单 6-2

```
BEGIN_PROPPAGEIDS(CPButton1Ctrl, 2)
    PROPPAGEID(CPButton1PropPage::guid)
    PROPPAGEID(CLSID_CFontPropPage)
END_PROPPAGEIDS(CPButton1Ctrl)
```

如您所见，此添加操作包括使用 PROPPAGEID() 宏添加一个标准属性页标识符。请注意，您还需要在 BEGIN_PROPPAGEIDS() 宏中将属性页数量从 "1" 更改为 "2"。

## 添加一些控件代码

迄今为止我们添加的所有代码都有助于完成有用的工作。现在是时候添加能够使控件执行有用工作的代码了。我们要做的第一件事是添加一些代码，以便我们的控件可以与客户端交换数据。例如，当您看到控件的属性对话框时，通常希望看到这些属性的当前值。同样，当您更改属性值时，您希望确保实际控件状态会发生变化。清单 6-3 显示了您需要添加的代码。

### 清单 6-3

```cpp
void CPButton1Ctrl::DoPropExchange (CPropExchange* pXP)
{
	ExchangeVersion(pXP, MAKELONG(_wVerMinor, _wVerMajor));
	COleControl::DoPropExchange(pXP);

	// Make all of our properties persistent.
	PX_Bool(pXP, "OnOff", m_OnOff, FALSE);
	PX_Long(pXP, "ModalResult", m_ModalResult, mrNone);
	PX_Long(pXP, "StdButtonType", m_StdButtonType, None);
}
```

PX_Bool() 函数的一个问题是，它不适用于 IDE 强制您用于属性的 VARIANT_BOOL 类型。您会发现开发者使用多种方法来处理此问题。例如，您可以编写一个新形式的 PX_Bool() 函数，以接受 VARIANT_BOOL 类型。有些开发者还使用 PX_Short(pX, "OnOff", m_OnOff, VARIANT_FALSE); 来使属性持久化，但这种方法在测试中被证明不可靠。但是，处理此问题的最简单方法是在 PButton1Ctrl.h 文件中将 VARIANT_BOOL 类型更改为 BOOL 类型。不要更改 IDL 中的条目。此技术在我们的示例和大多数其他情况下都能正常工作。

现在假设您希望按钮在用户将其插入到网页或其他布局时显示特定的标题。您可以在 OnReset() 函数中更改标题属性。清单 6-4 显示了您需要更改的代码。请注意，我们使用 COleControl 类函数来进行所需的更改。SetText() 函数允许我们更改按钮的标题。每次用户插入此控件时，都会出现标题“Button”。

### 清单 6-4

```cpp
void CPButton1Ctrl::OnResetState()
{
	// Resets defaults found in DoPropExchange
	COleControl::OnResetState();
}
```

