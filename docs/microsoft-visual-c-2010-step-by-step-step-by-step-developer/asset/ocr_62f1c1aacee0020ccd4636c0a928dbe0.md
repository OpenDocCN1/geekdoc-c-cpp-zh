```
case PrivilegeLevel.PremiumExecutive:
    convertedPrivilegeLevel = "Premium Executive";
    break;
}
return convertedPrivilegeLevel;
}
}
```

The signature of the Convert method is defined by the IValueConverter interface. The value parameter is the value in the class that you are converting from. (You can ignore the other parameters for now.) The return value from this method is the data bound to the property on the form. In this case, the Convert method converts a PrivilegeLevel value to a string. Notice that the value parameter is passed in as an object, so you need to cast it to the appropriate type before attempting to use it.

+   4. Add the ConvertBack method shown next in bold type to the PrivilegeLevelConverter class:

```
[ValueConversion(typeof(string), typeof(PrivilegeLevel))]
public class PrivilegeLevelConverter: IValueConverter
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