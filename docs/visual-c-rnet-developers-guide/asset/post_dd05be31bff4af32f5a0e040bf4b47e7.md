
There are also additional requirements for making things like the About dialog functional that you didn't need to worry about with the MFC version. (You'll find the About Box code on the source code CD.) The following sections describe each of the major code segments for this version of the control.

### Creating Persistent Properties

Making properties persistent when working with ATL is totally different from what you did with MFC. In fact, you'll make the required entries in the PButton2Ctl.H file instead of the CPP file. Listing 6-8 shows the code you'll need to add in bold.

## Listing 6-8

```
PROP_ENTRY("Caption", DISPID_CAPTION, CLSID_NULL)
PROP_ENTRY("Enabled", DISPID_ENABLED, CLSID_NULL)
PROP_ENTRY("Font", DISPID_FONT, CLSID_StockFontPage)
// Add the custom properties.
PROP_ENTRY("ModalResult", DISPID_MODALRESULT, CLSID_NULL)
PROP_ENTRY("OnOff", DISPID_ONOFF, CLSID_NULL)
PROP_ENTRY("StdButtonType", DISPID_STDBUTTONTYPE, CLSID_NULL)
```

These entries are relatively easy to understand. The PROP_ENTRY() macro takes three arguments. The first is the text name of the property as it'll appear in a Properties Window. The second is the dispatch identifier of the property. The third entry specifies a special dialog, if any, used to configure the property. Notice that the Font entry contains an entry of this sort—the stock font property page. If the property doesn't require any special configuration, then you need to supply the CLSID_NULL value as shown.

You may be wondering where the dispatch identifiers shown in Listing 6-8 came from. I defined them in the PButton2.IDL file, as shown in Listing 6-9 in bold. There isn't any requirement to create these entries, but doing so will make your code a lot easier to understand. If you don't create the DISPID values, then you'll need to use the numbers that ATL originally supplied (which means you'll need to keep some kind of reference for those numbers handy). You can also replace the ID values for the custom properties with their custom DISPID value counterparts for consistency.

## Listing 6-9

```
interface IPButton2Ctrl : IDispatch{
// Create some defines for the various dispatch IDs.
    const int DISPID_MODALRESULT = 1L;
    const int DISPID_ONOFF = 2L;
    const int DISPID_STDBUTTONTYPE = 3L;
}
```

### Defining Get/Put Methods for the Properties

Unlike the MFC version of our control, the ATL version uses Put, instead of Set methods to change the current value of a property. Fortunately, this is a difference in naming only, not a real difference in how ATL implements the method. However, you need to be careful when porting your code from one environment to the other because of these differences. You'll begin by defining the same series of member variables that we defined for the MFC version of the control, as shown in Listing 6-10.

## Listing 6-10

```
// Member variables for maintaining property state.
long m_ModalResult;
VARIANT_BOOL m_OnOff;
long m_StdButtonType;
```

Once you have some variables to use, you can add the code required to make the Get/Put methods work, as shown in Listing 6-11. While the methodology of this code should look familiar, you should also see some definite differences between this code and the MFC version.

## Listing 6-11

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

As you can see, the basic idea of setting and getting control properties is the same when using ATL; it's the actual implementation that varies. In this case, we're working with BSTR values. You don't have access to the COleControl class as you did in the MFC example. These changes account for a large part of the differences in the code shown in Listing 6-11.

Notice that there are a couple of additions to the MFC code. For one thing, you need to use the SetDirty() method to tell the control to update its property values. In addition, you'll want to use FireViewChange() method to ensure the control gets repainted to show any modifications to its appearance.

## Defining the OnClick() Event

Working with ATL, you need to monitor the user's mouse clicks and keystrokes to determine when to fire a click event. What this means is that two new Windows message handlers need to be added to our code: one monitors the left mouse button, while the other monitors the ENTER key. The following steps show how to add the two message handlers.

- 1. Click the Messages button in the Properties window. You'll see a list of messages you can override.
- 2. Highlight the WM_LBUTTONDOWN message. Select <Add> OnLButtonDown from the drop-down list box. This will add a new handler for a left mouse button down event.
- 3. Highlight the WM_KEYDOWN. Select <Add> OnKeyDown from the drop-down list box. Visual C++ will add the new message handler and take you directly to the new functions.

Now that we have some new functions to work with, let's look at the code required to make them work. Listing 6-12 shows the code for the WM_LBUTTONDOWN and WM_KEYDOWN message handlers. Normally, you require only these two handlers for a pushbutton.

## Listing 6-12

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
