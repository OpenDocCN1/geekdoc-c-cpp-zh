we all take for granted aren't visible when you first create an ActiveX control. A *stock property* is one that the parent class supports by default. Visual C++ enables you to select stock properties using the Property Name field in the Add Property Wizard dialog, as shown here.

![](bbox=[0.22, 0.16, 0.66, 0.39])

The second type is a custom property. A *custom property* is one that you've added to a particular class when you subclass it. One of them is the OnOff property that we'll use to create an On/Off control. We'll look at the process for doing this later in this chapter. The following table shows all the properties that we'll create in this example and tells you if they're custom or stock implementations.

| Property | Type |
|---|---|
| Caption | Stock |
| Enabled | Stock |
| Front | Stock |
| ModalResult | Custom |
| OnOff | Custom |
| StdButtonType | Custom |

To add a stock property, select its name from the Property Name field of the Add Property Wizard, verify that you have the Stock implementation type selected, then click Finish. Create all of the stock properties for this example program now.

We'll also need three custom properties: ModalResult, OnOff, and StdButtonType. To create these properties, type the names I've just mentioned into the Property Name field. You'll need to select a data type in the Property Type field as well. In this case, the ModalResult and StdButtonType properties are the LONG type, while OnOff is a VARIANT_BOOL. You have a choice between a member variable or get/set implementation. For this example, we'll use the Member Variable option. Add all of the custom properties to the example.

We also need to add a Click() event. Fortunately, you can add a stock Click handler to the control. Right-click CPushButtonCtrl in Class View and choose Add | Add Event from the context menu. You'll see an Add Event Wizard like the one shown next: