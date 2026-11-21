
case PrivilegeLevel.PremiumExecutive:
    retVal = (proposedNumberOfTickets <= 10);
    break;
}
return retVal;
}

This method examines the values in the proposedPrivilegeLevel and proposedNumberOfTickets parameters and tests them for consistency according to the business rules described earlier in this chapter. If the values are consistent, this method returns true; otherwise, it returns false.

- 5. Add the public PrivilegeLevel and NumberOfTickets properties shown next in bold type to the TicketOrder class. Note that the type of the PrivilegeLevel property is the PrivilegeLevel enumeration:

```
class Customer
{
    ...
    public PrivilegeLevel PrivilegeLevel
    {
        get { return this.privilegeLevel; }
        set
        {
            this.privilegeLevel = value;
            if (this.CheckPrivilegeAndNumberOfTickets(value, this.numberOfTickets))
            {
                throw new ApplicationException(
                    "Privilege level too low for this number of tickets");
            }
        }
    }

    public short NumberOfTickets
    {
        get { return this.numberOfTickets; }
        set
        {
            this.numberOfTickets = value;
            if (this.CheckPrivilegeAndNumberOfTickets(this.privilegeLevel, value))
            {
                throw new ApplicationException(
                    "Too many tickets for this privilege level");
            }

            if (this.numberOfTickets <= 0)
            {
                throw new ApplicationException(
                    "You must buy at least one ticket");
            }
        }
    }
}
```

The set accessors of these properties call the CheckPrivilegeAndNumberOfTickets method to verify that the privilegeLevel and the numberOfTickets fields match, and they raise an exception if the fields do not match.

Additionally, the set accessor for the NumberOfTickets property verifies that the user has specified at least one ticket. You do not need to verify that the user has specified a value for the PrivilegeLevel property because it defaults to Standard (the first item in the PrivilegeLevel enumeration).

- 6. Add the ToString method shown next in bold type to the TicketOrder class:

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

Converter methods reside in their own classes that must implement the IValueConverter interface. This interface defines two methods: Convert, which converts from the type used by the property in the class that is providing the data for the binding to the type displayed on the form, and ConvertBack, which converts the data from the type displayed on the form to the type required by the class.

## Create the converter class and methods

- 1. In the TicketOrder.cs file, add the following using statement to the list at the top of the file:

```
using System.Windows.Data;
```

The IValueConverter interface is defined in this namespace.

- 2. Add the PrivilegeLevelConverter class shown next to the end of the file, after the Customer class:

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter : IValueConverter
{
}
```

The text in brackets directly above the class is an example of an attribute. An attribute provides descriptive metadata for a class. The ValueConversion attribute is used by tools such as the WPF designer in the Design View window to verify that you are applying the class correctly when you reference it. The parameters to the ValueConversion attribute specify the type of the value displayed by the form (string) and the type of the value in the corresponding property in the class (PrivilegeLevel). You will see more examples of attributes in later chapters in this book.

- 3. In the PrivilegeLevelConverter class, add the Convert method shown here in bold type:

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter : IValueConverter
{
    public object Convert(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        PrivilegeLevel privilegeLevel = (PrivilegeLevel)value;
        string convertedPrivilegeLevel = String.Empty;
        switch (privilegeLevel)
        {
            case PrivilegeLevel.Standard:
                convertedPrivilegeLevel = "Standard";
                break;
            case PrivilegeLevel.Premium:
                convertedPrivilegeLevel = "Premium";
                break;
            case PrivilegeLevel.Executive:
                convertedPrivilegeLevel = "Executive";
                break;
            case PrivilegeLevel.PremiumExecutive:
                convertedPrivilegeLevel = "Premium Executive";
                break;
        }
        return convertedPrivilegeLevel;
    }
}
```

The signature of the Convert method is defined by the IValueConverter interface. The value parameter is the value in the class that you are converting from. (You can ignore the other parameters for now.) The return value from this method is the data bound to the property on the form. In this case, the Convert method converts a PrivilegeLevel value to a string. Notice that the value parameter is passed in as an object, so you need to cast it to the appropriate type before attempting to use it.

- 4. Add the ConvertBack method shown next in bold type to the PrivilegeLevelConverter class:

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter : IValueConverter
{
    ...
    public object ConvertBack(object value, Type targetType, object parameter,
        System.Globalization.CultureInfo culture)
    {
        PrivilegeLevel privilegeLevel = PrivilegeLevel.Standard;
        switch ((string)value)
        {
            case "Standard":
                privilegeLevel = PrivilegeLevel.Standard;
                break;
            case "Premium":
                privilegeLevel = PrivilegeLevel.Premium;
                break;
            case "Executive":
                privilegeLevel = PrivilegeLevel.Executive;
                break;
            case "Premium Executive":
                privilegeLevel = PrivilegeLevel.PremiumExecutive;
                break;
        }
        return privilegeLevel;
    }
}
```

The ConvertBack method is also part of the IValueConverter interface. In the ConvertBack method, the value parameter is now the value from the form that you
