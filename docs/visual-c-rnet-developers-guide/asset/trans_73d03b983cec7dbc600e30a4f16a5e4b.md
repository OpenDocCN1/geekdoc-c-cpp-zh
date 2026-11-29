

还有其他要求，用于使类似关于对话框的功能正常工作，而使用 MFC 版本时你不需要担心这些。（你可以在源代码光盘上找到关于框代码。）以下各节将介绍此版本控件的每个主要代码段。

### 创建持久属性

使用 ATL 使属性持久化与使用 MFC 时完全不同。事实上，你需要在 PButton2Ctl.H 文件中而不是 CPP 文件中进行所需的条目设置。清单 6-8 显示了你需要添加的代码，以粗体显示。

## 清单 6-8

```
PROP_ENTRY("Caption", DISPID_CAPTION, CLSID_NULL)
PROP_ENTRY("Enabled", DISPID_ENABLED, CLSID_NULL)
PROP_ENTRY("Font", DISPID_FONT, CLSID_StockFontPage)
// Add the custom properties.
PROP_ENTRY("ModalResult", DISPID_MODALRESULT, CLSID_NULL)
PROP_ENTRY("OnOff", DISPID_ONOFF, CLSID_NULL)
PROP_ENTRY("StdButtonType", DISPID_STDBUTTONTYPE, CLSID_NULL)
```

这些条目相对容易理解。PROP_ENTRY() 宏接受三个参数。第一个是属性的文本名称，它将在“属性”窗口中显示。第二个是属性的调度标识符。第三个条目指定用于配置属性的特殊对话框（如果有）。请注意，Font 条目包含此类条目——标准字体属性页。如果属性不需要任何特殊配置，则需要提供如所示的 CLSID_NULL 值。

你可能会好奇清单 6-8 中显示的调度标识符是从哪里来的。我在 PButton2.IDL 文件中定义了它们，如清单 6-9 中以粗体显示。创建这些条目没有强制要求，但这样做会让你的代码更易于理解。如果你不创建 DISPID 值，则需要使用 ATL 最初提供的数字（这意味着你需要随时准备好这些数字的某种参考）。你也可以将自定义属性的 ID 值替换为其自定义 DISPID 值对应项，以保持一致性。

## 清单 6-9

```
interface IPButton2Ctrl : IDispatch{
// Create some defines for the various dispatch IDs.
    const int DISPID_MODALRESULT = 1L;
    const int DISPID_ONOFF = 2L;
    const int DISPID_STDBUTTONTYPE = 3L;
}
```

### 为属性定义 Get/Put 方法

与我们控件的 MFC 版本不同，ATL 版本使用 Put 方法而不是 Set 方法来更改属性的当前值。幸运的是，这仅是命名上的差异，而非 ATL 实现方法的真正差异。但是，由于这些差异，你在将代码从一个环境移植到另一个环境时需要小心。你将首先定义与我们为 MFC 版本控件定义的相同一系列成员变量，如清单 6-10 所示。

## 清单 6-10

```
// Member variables for maintaining property state.
long m_ModalResult;
VARIANT_BOOL m_OnOff;
long m_StdButtonType;
```

有了可用的变量后，你可以添加使 Get/Put 方法正常工作所需的代码，如清单 6-11 所示。虽然此代码的方法应该看起来很熟悉，但你也应该看到此代码与 MFC 版本之间的一些明确差异。

## 清单 6-11

```
STDMETHODIMP CPButton2Ctrl::get_ModalResult(LONG* pVal)
{
    // Return the stored value.
    *pVal = m_ModalResult;

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::put_ModalResult(LONG newVal)
{
    // Set the ModalResult value.
    m_ModalResult = newVal;

    // Register the update
    SetDirty(true);
    FireViewChange();

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::get_OnOff(VARIANT_BOOL* pVal)
{
    // Return the stored value.
    *pVal = m_OnOff;

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::put_OnOff(VARIANT_BOOL newVal)
{
    // Set the ModalResult value.
    m_OnOff = newVal;

    // If the programmer set the OnOff property true,
    // take appropriate action.
    if (m_OnOff)
    {
        m_bstrCaption = T2BSTR("On"); // Change the caption.
        m_SetOn = TRUE; // Set an internal caption flag.
        m_ModalResult = mrOn; // Set the modal result value.
    }
    else
    {
        m_bstrCaption = T2BSTR("Button"); // Restore default caption.
        m_SetOn = FALSE; // Turn our caption flag off.
        m_ModalResult = mrNone; // Use the default modal result.
    }

    // Register the update
    SetDirty(true);
    FireViewChange();

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::get_StdButtonType(LONG* pVal)
{
    // Return the stored value.
    *pVal = m_StdButtonType;

    // Return a non-error message
    return S_OK;
}

STDMETHODIMP CPButton2Ctrl::put_StdButtonType(LONG newVal)
{
    // Set the ModalResult value.
    m_StdButtonType = newVal;

    // Skip if the OnOff option is true.
    if (m_OnOff)
        return S_OK;

    // Change the modal result and button
    // caption to match the user selection.
    switch (m_StdButtonType)
    {
    case 0:
        m_ModalResult = mrNone;
        m_bstrCaption = T2BSTR("Button");
        break;
    }

    // Cases 1 through 8 on source code CD.
    //
    // case 9:
    m_ModalResult = mrOff;
    m_bstrCaption = T2BSTR("Off");
    }

    // Register the update
    SetDirty(true);
    FireViewChange();

    // Return a non-error message
    return S_OK;
}
```

如你所见，使用 ATL 时，设置和获取控件属性的基本思路是相同的；变化的是实际实现。在此示例中，我们使用 BSTR 值。你无法像在 MFC 示例中那样访问 COleControl 类。这些变化占清单 6-11 中所示代码差异的很大一部分。

请注意，MFC 代码中有一些新增内容。首先，你需要使用 SetDirty() 方法来告知控件更新其属性值。此外，你还需要使用 FireViewChange() 方法，以确保控件重新绘制并显示其外观的任何修改。

## 定义 OnClick() 事件

使用 ATL 时，你需要监视用户的鼠标单击和按键，以确定何时触发单击事件。这意味着需要在代码中添加两个新的 Windows 消息处理程序：一个监视左鼠标按钮，另一个监视 ENTER 键。以下步骤展示了如何添加这两个消息处理程序。

- 1. 在“属性”窗口中单击“消息”按钮。你将看到可重写的消息列表。
- 2. 高亮显示 WM_LBUTTONDOWN 消息。从下拉列表框中选择 <Add> OnLButtonDown。这将为左鼠标按钮按下事件添加一个新处理程序。
- 3. 高亮显示 WM_KEYDOWN。从下拉列表框中选择 <Add> OnKeyDown。Visual C++ 将添加新的消息处理程序并直接带你进入新函数。

现在我们有了一些可用的新函数，让我们来看看使它们正常工作所需的代码。清单 6-12 显示了 WM_LBUTTONDOWN 和 WM_KEYDOWN 消息处理程序的代码。通常，对于推送按钮，你只需要这两个处理程序。

## 清单 6-12

```
LRESULT CPButton2Ctrl::OnLButtonDown(UINT uMsg,
WPARAM wParam,
LPARAM lParam,
BOOL& bHandled)
{
    // Perform the normal button processing.
    m_ctlButton.DefWindowProc(uMsg, wParam, lParam);

    // See if the OnOff flag is set. If so, change
    // the caption and internal caption flag.
    if (m_OnOff)
    {
        if (m_SetOn)
        {
            m_bstrCaption = T2BSTR("Off");
            m_SetOn = FALSE;
            m_ModalResult = mrOff;
            m_ctlButton.SetWindowText(_T("Off"));
        }
    }
    else
    {
        m_bstrCaption = T2BSTR("On");
        m_SetOn = TRUE;
        m_ModalResult = mrOn;
        m_ctlButton.SetWindowText(_T("On"));
    }

    // Perform the default action.
    Fire_Click();

    return 0;
}

LRESULT CPButton2Ctrl::OnKeyDown(UINT uMsg,
                                 WPARAM wParam,
                                 LPARAM lParam,
                                 BOOL& bHandled)
{
    // Perform the normal button processing.
    m_ctlButton.DefWindowProc(uMsg, wParam, lParam);

    // Determine the current key code. If the key code is
    // the Enter key, then change the button status; otherwise,
    // exit.
    if (! (wParam == 13))
    {
        return 0;
    }

    // See if the OnOff flag is set. If so, change
    // the caption and internal caption flag.
    if (m_OnOff)
    {
        if (m_SetOn)
        {
            m_bstrCaption = T2BSTR("Off");
            m_SetOn = FALSE;
            m_ModalResult = mrOff;
            m_ctlButton.SetWindowText(_T("Off"));
        }
    }
}
```

