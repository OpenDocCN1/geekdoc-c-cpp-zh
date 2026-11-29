
We all take for granted aren't visible when you first create an ActiveX control. A *stock property* is one that the parent class supports by default. Visual C++ enables you to select stock properties using the Property Name field in the Add Property Wizard dialog, as shown here.

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_167_0.png)

The second type is a custom property. A *custom property* is one that you've added to a particular class when you subclass it. One of them is the OnOff property that we'll use to create an On/Off control. We'll look at the process for doing this later in this chapter. The following table shows all the properties that we'll create in this example and tells you if they're custom or stock implementations.

| Property | Type |
|---|---|
| Caption | Stock |
| Enabled | Stock |
| Font | Stock |
| ModalResult | Custom |
| OnOff | Custom |
| StdButtonType | Custom |

To add a stock property, select its name from the Property Name field of the Add Property Wizard, verify that you have the Stock implementation type selected, then click Finish. Create all of the stock properties for this example program now.

We'll also need three custom properties: ModalResult, OnOff, and StdButtonType. To create these properties, type the names I've just mentioned into the Property Name field. You'll need to select a data type in the Property Type field as well. In this case, the ModalResult and StdButtonType properties are the LONG type, while OnOff is a VARIANT_BOOL. You have a choice between a member variable or get/set implementation. For this example, we'll use the Member Variable option. Add all of the custom properties to the example.

We also need to add a Click() event. Fortunately, you can add a stock Click handler to the control. Right-click CPushButtonCtrl in Class View and choose Add | Add Event from the context menu. You'll see an Add Event Wizard like the one shown next:

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_168_0.png)

## Defining the Property Pages

Now it's time to add some functionality to the default property page. You access it by double-clicking IDD_PROPPAGE_PBUTTON1 in the Dialog folder of Resource View. Developers use the property page for a variety of purposes—most of them configuration oriented.

There are two standard sizes of the property page supported by Visual C++. The small size, which is the default for an ActiveX control, is 250x62. This is going to be too small for our purposes, so we'll need to resize it to the large property page size of 250x110. Make sure you use one size or the other when creating a control. Nothing bad will happen if you don't use a standard size, but users get warning messages saying that you didn't use a standard-sized property page.

What we'll do now is add a method for defining standard button types to the page, as shown in Figure 6-1. These are radio buttons. You'll need ten of them. (Don't worry about how to configure them just now; I'll tell you how in the paragraphs that follow.) Each radio button should have a different ID so that you can detect which one the user clicks (see the ID field on the General page of the Radio Button Properties dialog).

![](img/b4bb46e2ff9c96ab56b7a71c2e2aa85e_168_1.png)

Figure 6-1: The Property Page dialog allows the user to create standard button types in addition to the on/off button.

You'll need to make a few subtle changes to your radio buttons before they look like the ones in Figure 6-1. First, select True for the Push-like property of each button. You'll also need to place the radio buttons into a group so that the current selection gets deselected when you choose a new button. To place the radio buttons in a group set the Group and the Tabstop properties to True on the first radio button (IDC_RADIO1). Set only the Tabstop property to True for all of the other radio buttons, or you'll end up with ten groups of one button instead of one group of ten buttons. Visual C++ starts with the first button it sees that has the Group checkbox selected as the starting point for the group. The group continues with each radio button in tab order until Visual C++ sees the next one with the Group checkbox selected.

We have to do one more thing with the radio buttons in this dialog. To create an OLE connection between the radio buttons and the ActiveX control, you have to assign their output to an OLE property. Begin by creating a public integer value named m_StdButtonType in the PButton1PropPage.h file. You'll also need to add the code (in bold) shown in Listing 6-1 to the PButton1PropPage.cpp file.

### Listing 6-1

```
void CPButton1PropPage::DoDataExchange(CDataExchange* pDX)
{
    DDP_Radio(pDX, IDC_RADIO1, m_StdButtonType, _T("StdButtonType")
);
    DDX_Radio(pDX, IDC_RADIO1, m_StdButtonType);
    DDP_PostProcessing(pDX);
}
```

The DDP_Radio() call synchronizes the content of the IDC_RADIO1 group with the StdButtonType property. The DDX_Radio() call manages transfer of int data from the radio button group to the m_StdButtonType variable.

One of the stock properties we added was the Font property. MFC automatically manages many of the stock properties for you. However, in the case of the Font property, you do need to perform a little extra work. Look in the PButton1Ctrl.cpp file and you'll see a list of property page identifiers. This list normally contains just one item, the default property page. To add font support to your control, you'll also need to add the stock Font property page, as shown in Listing 6-2.

### Listing 6-2

```
BEGIN_PROPPAGEIDS(CPButton1Ctrl, 2)
    PROPPAGEID(CPButton1PropPage::guid)
    PROPPAGEID(CLSID_CFontPropPage)
END_PROPPAGEIDS(CPButton1Ctrl)
```

As you can see, the addition consists of adding a stock property page identifier using the PROPPAGEID() macro. Notice that you also have to change the number of property pages from "1" to "2" in the BEGIN_PROPPAGEIDS() macro.

## Adding Some Control Code

All of the code we've added so far helped useful work. Now it's time to add code that enables the control to perform useful work. The first thing we want to do is add some code so our control can exchange data with the client. For example, when you see a properties dialog for a control, you normally want to see the current values of those properties. Likewise, when you change a property value, you want to be sure that the actual control state will change. Listing 6-3 shows the code you'd need to add.

### Listing 6-3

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

One of the problems with the PX_Bool() function is that it doesn't work with the VARIANT_BOOL type that the IDE forces you to use for properties. You'll find that developers use a number of methods to deal with this problem. For example, you could write a new form of the PX_Bool() function that will accept the VARIANT_BOOL type. Some developers also use PX_Short(pX, "OnOff", m_OnOff, VARIANT_FALSE); to make the property persistent, but this method proves unreliable in testing. However, the easiest way of dealing with the problem is to change the VARIANT_BOOL type into a BOOL in the PButton1Ctrl.h file. Don't change the entry in the IDL. This technique works fine in our example and in most other situations.

Now let's say that you want the button to display a specific caption when the user inserts it onto a Web page or other layout. You can change the caption property in the OnReset() function. Listing 6-4 shows the code you'll need to change. Notice that we use the COleControl class functions to make the required change. The SetText() function allows us to change the caption of the button. Every time the user inserts this control, the caption of "Button" will appear.

### Listing 6-4

```cpp
void CPButton1Ctrl::OnResetState()
{
	// Resets defaults found in DoPropExchange
	COleControl::OnResetState();
}
```
