in the field next to the OnClick entry and choose <Add> OnClick from the list. Visual C++ will add a new method for you.

Now it's time to add some code to the **OnClick()** function. Click the Edit Code button, and Visual C++ will take you to the new function. Listing 6-6 shows the code you'll need to add.

# Listing 6-6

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

Using a VARIANT_BOOL type for the OnOff property enables the user to see a nice drop-down list box containing True and False. Wouldn't it be nice if you could also provide a drop-down list box for ModalResult and StdButtonType? To make this feature work, you need to add the two enumerations shown in Listing 6-7. Add them to both the beginning of the IDL file (right beneath the #include statements) and to the Public area of the class definition in the PButton1Ctrl.h file.

# Listing 6-7