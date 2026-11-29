

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_60_0.png)

请注意，您也可以右键单击月历控件（Month Calendar Control），从上下文菜单中选择“添加变量”（Add Variable）以显示“添加成员变量向导”（Add Member Variable Wizard）。如您所见，“添加成员变量向导”可让您控制的内容远不止变量名和类型。此对话框还包含用于控制变量作用域以及一些数据输入选项的设置，例如变量可保存的最小值和最大值。Visual C++ 仅会启用适用于该控件的条目，因此您会发现在此示例中 Visual C++ 已禁用其中许多条目。Visual C++ 永远不会禁用的唯一字段是“注释”（Comment），它允许您为新的内存变量编写文档。由于这是我们的第一个月历控件，请在“变量名”（Variable Name）字段中键入 m_Calendar1。在“注释”（Comment）字段中键入“一个月份选择日历控件变量”（A month selection calendar control variable）。单击“完成”（Finish）以创建变量。Visual C++ 将打开 DialogDlg.H 和 DialogDlg.CPP 文件，以便您查看更改的结果。

我们还需要为编辑控件（Edit Control）添加一个成员变量。选择“Dialog.RC”选项卡，右键单击编辑控件，并从上下文菜单中选择“添加变量”。在“变量名”字段中键入 m_Result，在“注释”字段中键入“包含用户选择的结果”（Contains the results of the user selection）。单击“完成”以创建变量。现在，您已拥有应用程序运行所需的输入和输出。

检测控件的用户更改是我们接下来需要做的事情。选择“Dialog.RC”选项卡，以便您可以再次看到对话框设计区域。右键单击日历控件（Calendar control），您将看到一个上下文菜单。从该菜单中选择“添加事件处理程序”（Add Event Handler），您将看到类似于此的“事件处理程序向导”（Event Handler Wizard）对话框：

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_61_0.png)

如您所见，向导使用“类列表”（Class List）字段来控制“消息类型”（Message Type）字段的内容。“消息类型”字段中的选择将更改“函数处理程序名”（Function Handler Name）和“处理程序描述”（Handler Description）字段中的条目。事实上，在此情况下，您无法修改“处理程序描述”字段的内容。“命令名”（Command Name）字段始终包含您最初从设计区域选择的控件的名称。

“事件处理程序向导”对话框包含控件可监视的所有事件的完整列表。程序员在控件的设计阶段设置了这些事件。在此示例中，我们希望监视 MCN_SELCHANGE 事件。该事件监视日历中的用户选择。如果您希望等到用户实际做出选择，则应改用 MCN_SELECT 事件。您会发现，其他日历事件监视的功能包括系统主题更改等。

突出显示 MCN_SELCHANGE 事件条目，然后单击“添加并编辑”（Add and Edit）按钮。Visual C++ 将创建一个空函数。现在您只需添加一些代码使其工作即可。清单 2-4 显示了使该控件正常工作所需的代码。

## Listing 2-4

```
void CDialogDlg::OnMcnSelchangeMonthcalendar2(NMHDR *pNMHDR, LRESULT *pResult)
{
    CString cSelectedDate; // Date selected by user.
    CString cDay;        // Selected day.
    CString cYear;       // Selected year.
    CTime cSelDate;      // The selected date from the calendar.

    LPNMSELCHANGE pSelChange =
    reinterpret_cast<LPNMSELCHANGE>(pNMHDR);

    // Get the date from the calendar control.
    m_Calendar1.GetCurSel(cSelDate);

    // Get day from calendar control.
    itoa(cSelDate.GetDay(), cDay.GetBuffer(2), 10);
    cDay.ReleaseBuffer(-1);
    cSelectedDate = cDay;

    // Get month from calendar control.
    switch (cSelDate.GetMonth())
    {
    case 1:
        cSelectedDate = cSelectedDate + " January ";
        break;
    case 2:
        cSelectedDate = cSelectedDate + " February ";
        break;
    case 3:
        cSelectedDate = cSelectedDate + " March ";
        break;
    case 4:
        cSelectedDate = cSelectedDate + " April ";
        break;
    case 5:
        cSelectedDate = cSelectedDate + " May ";
        break;
    case 6:
        cSelectedDate = cSelectedDate + " June ";
        break;
    case 7:
        cSelectedDate = cSelectedDate + " July ";
        break;
    case 8:
        cSelectedDate = cSelectedDate + " August ";
        break;
    case 9:
        cSelectedDate = cSelectedDate + " September ";
        break;
    case 10:
        cSelectedDate = cSelectedDate + " October ";
        break;
    case 11:
        cSelectedDate = cSelectedDate + " November ";
        break;
    case 12:
        cSelectedDate = cSelectedDate + " December ";
    }

    // Get the year.
    itoa(cSelDate.GetYear(), cYear.GetBuffer(4), 10);
    cYear.ReleaseBuffer(-1);
    cSelectedDate = cSelectedDate + cYear;

    // Display the date.
    m_Result.SetWindowText("You clicked on: " + cSelectedDate);

    *pResult = 0;
}
```

此时，您可以运行应用程序，它实际上会执行某些操作。尝试生成并运行应用程序。双击任意日期，您将在 IDC_RESULT 中看到类似于图 2-5 所示的消息。基本上，它以易于读取的格式显示您从日历控件中选择的日期。虽然这现在可能似乎不太有用，但您可以轻松地以多种方式扩展此实用程序。例如，每次双击日期时，都可以弹出一个小记事本。这样，您可以根据需要为每一天输入备注。不用说，您很快就不会用此实用程序取代联系人管理器，但它对于短笔记来说效果非常好。此类实用程序在笔记本电脑上尤其有帮助，因为空间有限，您不希望大型应用程序耗尽电池。

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_63_0.png)

图 2-5：示例对话框应用程序显示一个对话框，告诉您选择的日期。

日历控件确实提供了大量附加功能——其中大部分我们不会在本章中介绍。一个很有用的功能是在电话通话期间四处浏览后，提供一个将日期重置为当天的按钮。添加这样的按钮很容易。只需将其放置在对话框中已出现的“取消”（Cancel）按钮下方即可。“重置日期”（Reset Date）按钮的 ID 为 IDC_RESET_DATE，标题为“重置日期”。如果将控件定位在 243, 39 并将其大小设置为 50x14，则对话框效果最佳。

既然我们有了按钮，让我们为它添加一些代码。右键单击按钮，并从上下文菜单中选择“添加事件处理程序”。您将看到一个“事件处理程序向导”对话框。选择 BN_CLICKED 事件，然后单击“添加并编辑”。您将看到一个空过程。清单 2-5 提供了使过程正常工作所需的代码。

## Listing 2-5

```
void CDialogDlg::OnBnClickedResetDate()
{
    CTime oCurrent; // Current date and time.

    // Reset selected calendar date to today.
    m_Calendar1.SetCurSel(oCurrent.GetCurrentTime());
}
```

现在，每当您单击“重置日期”按钮时，日历控件都会将您带回当前月份和年份。虽然这段代码并不复杂，但它展示了向基于对话框的应用程序添加功能而又不使其过于笨拙难用的一种方法。当然，即使只有几个这样的按钮，过一段时间后也可能变得相当麻烦。

## 编写文本编辑型单文档应用程序

Microsoft Visual C++ 向导的每个版本都有所改进，因此使用向导生成可运行应用程序不应该让您感到惊讶。然而，在初次设置应用程序时，不够细心的人可能会遗漏一些事项。

本节将介绍单文档应用程序——您可能可以将其用作小型文本编辑器或其他轻量级通用文档编辑器。在此示例中，我们将创建一个富文本编辑器，目前它几乎只能让您编辑文本。本书后面将为该程序添加功能，使其变得更有价值。

## 创建基本应用程序

要开始此项目，请在“开始”页上选择“新建项目”以显示“新建项目”对话框。选择“MFC 应用程序”项目类型。在“项目名”字段中键入一个名称。示例应用程序使用 Sngl_Doc 作为应用程序名称，但您可以使用任何喜欢的名称。单击“确定”，您将看到“MFC 应用程序向导”对话框。选择“应用程序类型”。选择“单文档”选项。

某些应用程序需要作为其他应用程序生成的数据的容器。例如，您的字处理器可能需要保存由 CAD 应用程序创建的图形。Visual C++ .NET 与以前版本一样处理此问题——通过使用容器选择选项。单击“复合文档支持”（Compound Document Support）。您将看到类似于此处所示的对话框：

