

```
//Modify the control appearance.
COleControl::SetText("Button");
}
```

现在我们已有交换信息的方法，并已将控件设置为所需外观，是时候实现我们创建的三个自定义属性了。每次创建自定义属性时，都需要定义一些代码来使该属性发挥作用。否则，它就会原地不动，什么也不做。清单 6-5 显示了需要添加的代码，以实现 ModalResult、OnOff 和 StdButtonType 属性。请注意，我已移除源代码 CD 中会出现的一些重复代码。我将在下一节解释这段代码的内部工作原理。目前，你只需要知道它实现了我们创建的属性。

### 清单 6-5

```
void CPButton1Ctrl::OnModalResultChanged(void)
{
    AFX_MANAGE_STATE(AfxGetStaticModuleState());

    //Set the modified flag.
    SetModifiedFlag();
}

void CPButton1Ctrl::OnStdButtonTypeChanged(void)
{
    AFX_MANAGE_STATE(AfxGetStaticModuleState());

    // Change the modal result and button
    // caption to match the user selection.
    switch (m_StdButtonType)
    {
    case 0:
        m_ModalResult = mrNone;
        COleControl::SetText("Button");
        break;

    // Cases 1 through 8 on source code CD.
    // case 9:
    case 9:
        m_ModalResult = mrOff;
        COleControl::SetText("Off");
}

// Set the OnOff property to false
// since the user selected another type.
m_OnOff = FALSE;

// Set the modified flag.
SetModifiedFlag();
}
```

```
void CPButton1Ctrl::OnOffChanged(void)
{
    AFX_MANAGE_STATE(AfxGetStaticModuleState());

    // If the programmer set the OnOff property true,
    // take appropriate action.
    if (m_OnOff)
    {
        COleControl::SetText("On");    // Change the caption.
        m_SetOn = TRUE;                // Set an internal caption flag.
        m_ModalResult = mrOn;          // Set the modal result value.
    }
    else
    {
        COleControl::SetText("Button"); // Restore default caption.
        m_SetOn = FALSE;               // Turn our caption flag off.
        m_ModalResult = mrNone;        // Use the default modal
    }

    // Set the modified flag.
    SetModifiedFlag();
}
```

此时，用户可以更改属性。但是，当用户单击按钮时会发生什么？如果他或她使用的是标准按钮类型之一，OnOff 控件将返回模态结果值。但是，OnOff 控件还有一种特殊行为。如果将 OnOff 属性设置为 True，则当用户单击按钮时，按钮应在开和关之间切换。我们需要添加一些特殊事件代码来处理这种情况。在“属性”窗口中单击“重写”按钮，你将看到可重写的事件列表。单击 OnClick 条目旁边字段中的下拉箭头，并从列表中选择 <添加> OnClick。Visual C++ 将为你添加一个新方法。

现在是时候向 **OnClick()** 函数添加一些代码了。单击“编辑代码”按钮，Visual C++ 将带你进入新函数。清单 6-6 显示了需要添加的代码。

### 清单 6-6

```
void CPButton1Ctrl::OnClick(USHORT iButton)
{
    // See if the OnOff flag is set. If so, change
    // the caption and internal caption flag. The effect
    // you should see from this code is a toggling of the
    // caption text.
    if (m_OnOff)
    {
        if (m_SetOn)
        {
            COleControl::SetText("Off");
            m_SetOn = FALSE;
            m_ModalResult = mrOff;
        }
        else
        {
            COleControl::SetText("On");
            m_SetOn = TRUE;
            m_ModalResult = mrOn;
        }
    }

    // Call the default OnClick processing.
    COleControl::OnClick(iButton);
}
```

为 OnOff 属性使用 VARIANT_BOOL 类型，使用户可以看到包含 True 和 False 的漂亮下拉列表框。如果也能为 ModalResult 和 StdButtonType 提供下拉列表框，那该多好啊？要使此功能正常工作，你需要添加清单 6-7 中显示的两个枚举。将它们添加到 IDL 文件开头（在 #include 语句下方）以及 PButton1Ctrl.h 文件中类定义的 Public 区域。

### 清单 6-7

```
// Define the valid ModalResult property values.
typedef enum ModalType
{
    mrNone = -1L,
    mrOk = 1L,
    mrCancel = 2L,
    mrAbort = 3L,
    mrRetry = 4L,
    mrIgnore = 5L,
    mrYes = 6L,
    mrNo = 7L,
    mrOn = 8L,
    mrOff = 9L,
} MODALTYPE;
```

```
// Define the valid StdButtonType property values.
typedef enum StdButton
{
    None = 0L,
    OK = 1L,
    Cancel = 2L,
    Abort = 3L,
    Retry = 4L,
    Ignore = 5L,
    Yes = 6L,
    No = 7L,
    On = 8L,
    Off = 9L,
} STDBUTTON;
```

添加枚举有所帮助，但你还需要更改 IDL 文件中的两个属性。请注意，属性的类型仍为 long。我们所做的只是将枚举分配给属性，以便为用户提供帮助。以下是为启用下拉列表框而需要对这两个属性进行的小而重要的更改。

```
[id(1), helpstring("property ModalResult")] ModalType ModalResult;
[id(2), helpstring("property StdButtonType")] StdButton StdButtonType;
```

最后的编码项是一个特殊变量。你会注意到，我在代码中不断提到 m_SetOn 成员变量，但该变量目前不是类的一部分。你只需将其作为 BOOL 类型添加到 PButton1Ctrl.h 文件的 Protected 区域即成。

## 将代码拆分成片段

让我们开始拆解这段代码。你修改的第一个函数是 DoPropExchange()。

在本示例中，此函数仅执行一项服务——它使你能够使自定义属性持久化。基本上，PX_-系列函数调用将特定属性的值从一个会话存储到下一个会话。你定义的每种变量类型都有一个函数调用。它们每个都接受四个变量，如下所示：

```
PX_Bool( pX, "OnOff", m_OnOff, FALSE );
```

第一个变量是指向属性交换结构的指针。Visual C++ 会自动为你定义此结构——你只需使用它即可。第二个参数包含属性的外部名称，即用户在“属性”窗口中看到的名称。第三个参数是属性的内部名称。你将在整个程序中使用它来定义属性。最后，我们必须为属性定义一个默认值。

接下来需要修改的函数是 OnResetState()。此函数提供用户将组件添加到窗体时将看到的一些美观细节。在此示例中，我们将为组件提供一个默认标题。需要记住的重要一点是，OnResetState() 函数允许你执行使用控件所需的任何设置。

代码消息处理程序部分中三个修改的函数有两个需要进行某种更改。ModalResultChanged() 函数不需要任何修改，因此我在此不予讨论。与 ModalResultChanged() 函数关联的属性 ModalResult 会由其他两个函数更改。我们将首先查看 OnChanged() 函数。我们需要做的是设置内部标题标志和初始标题。如果程序员将 OnOff 属性设置为 True，我们将通过将标题设置为 On 来将控件设置为开/关切换按钮。当推按钮用作开/关切换时，我们还会提供不同的模态结果值。请注意，m_OnOff 内部属性变量跟踪标志的状态。m_SetOn 内部属性跟踪 OnOff 控件的当前状态（开或关）。由于按钮最初为开，我们将 m_SetOn 标志设置为 True。

现在是时候查看 ActiveX 控件属性页功能所需的处理了。OnStdButtonTypeChanged() 函数只不过是一个简单的 case 语句。它根据需要更改按钮的 Caption 和 ModalResult 属性，以创建各种默认按钮类型。请注意，如果用户选择默认按钮类型，我们还必须关闭 OnOff 推按钮处理。

OnClick() 消息处理函数在运行期间处于活动状态。有两个处理级别。首先，代码确定程序员是否将此按钮定义为开/关切换。如果是，它会更改内部状态变量 (m_SetOn) 和按钮标题。该函数在开和关之间切换按钮状态。代码完成内部处理后，它会调用默认的 OnClick 处理例程。如果不调用此默认例程，ActiveX 控件将跳过你附加到按钮事件的任何特定于编程环境的代码。例如，如果你在 Visual C++ 应用程序中使用此控件，Visual C++ 将忽略附加到公开事件的任何代码。

## ATL ActiveX 控件示例

本章这一节将介绍我们在上一节中使用 MFC 创建的组件的 ATL 版本。你会发现，使用 ATL 创建组件的许多过程与上一节所做的完全不同，因为 ATL 对你需要的内容假设得少得多。

