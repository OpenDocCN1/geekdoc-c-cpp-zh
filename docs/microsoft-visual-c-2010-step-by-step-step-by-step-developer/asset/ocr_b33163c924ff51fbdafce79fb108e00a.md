The set accessors of these properties call the CheckPrivilegeAndNumberOfTickets method to verify that the privilegeLevel and the numberOfTickets fields match, and they raise an exception if the fields do not match.

Additionally, the set accessor for the NumberOfTickets property verifies that the user has specified at least one ticket. You do not need to verify that the user has specified a value for the PrivilegeLevel property because it defaults to Standard (the first item in the PrivilegeLevel enumeration).

+   6. Add the ToString method shown next in bold type to the TicketOrder class:

```
class TicketOrder
{
    ...
    public override string ToString()
    {
        string formattedString = String.Format("Event: {0}\tCustomer: {1}\tPrivilege: {2}\tTickets: {3}",
        this.eventName, this.customerReference,
        this.privilegeLevel.ToString(), this.numberOfTickets.ToString());
        return formattedString;
    }
}
```

You will use this method to display the details of ticket orders to verify that the data is correct.

The next step is to bind the privilegeLevel combo box and the numberOfTickets slider control on the form to these new properties. However, if you stop and think for a moment, you will realize that there is a small problem with the PrivilegeLevel property. You need to bind the Text property of the privilegeLevel combo box to the PrivilegeLevel property of the TicketOrder object created by the form. The type of the Text property is string. The type of the PrivilegeLevel property is PrivilegeLevel (an enumeration). You must convert between string and PrivilegeLevel values for the binding to work. Fortunately, with the binding mechanism implemented by WPF, you can specify a converter class to perform actions such as this.

> Note A WPF binding can automatically convert between an enumeration and a string if the string values are identical to the names of each element in the enumeration. In the Ticket Order application, the first three items in the privilegeLevel combo box (Standard, Premium, and Executive) correspond directly to elements with the same names in the PrivilegeLevel enumeration. However, the final item in the combo box is Premium Executive (with a space), but the corresponding element in the enumeration is called PremiumExecutive (without a space). The WPF binding cannot convert between these two values, so a converter class is required.

Converter methods reside in their own classes that must implement the IValueConverter interface. This interface defines two methods: Convert, which converts from the type used by the property in the class that is providing the data for the binding to the type displayed on