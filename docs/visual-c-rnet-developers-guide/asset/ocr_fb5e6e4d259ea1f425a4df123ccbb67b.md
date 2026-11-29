```
//Modify the control appearance.
ColeControl::SetText("Button");
}
```

Now that we have a method for exchanging information and we've set the control up the way we want it to look, it's time to implement the three custom properties that we created. Every time you create a custom property, you'll need to define some code to make that property do something. Otherwise, it'll just sit there and do nothing at all. Listing 6-5 shows the code you'll need to add to implement the ModalResult, OnOff, and StdButtonType properties. Note that I've removed some of the repeated code that you'll find on the source code CD. I'll explain the inner workings of this code in the next section. For right now, all you need to know is that it implements the properties we created.

# Listing 6-5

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
        ColeControl::SetText("Button");
        break;

    // Cases 1 through 8 on source code CD.
    // case 9:
    case 9:
        m_ModalResult = mrOff;
        ColeControl::SetText("Off");
```