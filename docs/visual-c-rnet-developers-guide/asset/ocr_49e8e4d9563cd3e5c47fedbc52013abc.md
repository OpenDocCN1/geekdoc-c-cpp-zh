makes no assumptions about how you want to create the control--it creates the most basic form available without considering any special features of a subclassed control. With that in mind, you need to change the control's OnCreate() method as shown in Listing 6-14 to take better advantage of the inherent features that control has to offer.

# Listing 6-14

```
LRESULT OnCreate(UINT /*uMsg*/, WPARAM /*wParam*/, LPARAM
/*lParam*/, BOOL&
/*bHandled*/)
{
// Determine how big to make the control.
// Tell Visual C++ that we'll be converting BSTR values.
USES_CONVERSION;
// Determine how big to make the control.
RECT rc;
GetWindowRect(&rc);
rc.right -= rc.left;
rc.bottom -= rc.top;
rc.top = rc.left = 0;

// Make sure you modify the default Create() method syntax
// to create the kind of button that you want.
m_ctlButton.Create(m_hWnd, rc,
OLE2T(m_bstrCaption),
BS_PUSHBUTTON | WS_VISIBLE | WS_CHILD | WS_TABSTOP);
// Return non-error result.
return 0;
}
```

For the most part you'll find that ATL creates a simple box for you to look at, and it's up to you to do something with it. In this case, we add a caption to the pushbutton and give it some of the standard pushbutton flags. The flags you add will depend on the type of control you're creating. In some cases, the default ATL settings will work just fine; but in most cases, you'll need to make some minor changes. Obviously, the control has to support the flags you choose.

Visual C++ users will see a problem almost instantly after they compile the control code and try to use it within a Visual C++ application. What they'll get for a default presentation in the IDE is a blank white box. Fortunately, the control appears as normal when you compile and run the application. The problem is that Visual C++ doesn't InPlaceActivate the control. As a result, the OnPaint() method never gets called to paint the control on screen, and the ATL implementation for OnDraw() doesn't do anything. Listing 6-15 shows one way to get around this problem by implementing the OnDraw() method yourself.