If you're writing a binding converter specifically for WhatSize to convert floating-point numbers to strings with no decimal points, the Convert method can be as simple as this:

```
```csharp
public object Convert(object value, Type targetType, object parameter, string language)
{
    return ((double)value).ToString("F0");
}
```
```

But it's more common to generalize binding converters. For example, it might be useful for the converter to handle value arguments of any type that implements the IFormattable interface, which includes double as well as all the other numeric types and DateTime. The IFormattable interface defines a ToString method with two arguments: a formatting string and an object that implements IFormatProvider, which is generally a CultureInfo object.

Besides value and targetType, the Convert method also has parameter and language arguments. These come from two properties of the Binding class named ConverterParameter and ConverterLanguage, which are generally set right in the XAML file. This means that the formatting specification for ToString can be provided by the parameter argument to Convert, and a CultureInfo object could be created from the language argument. Here's one possibility:

Project: WhatSizeWithBindingConverter | File: FormattedStringConverter.cs

```
```csharp
using System;
using System.Globalization;
using Windows.UI.Xaml.Data;

namespace WhatSizeWithBindingConverter
{
    public class FormattedStringConverter : IValueConverter
    {
        public object Convert(object value, Type targetType, object parameter, string language)
        {
            if (value is IFormattable &&
                parameter is string &&
                !String.IsNullOrEmpty(parameter as string) &&
                targetType == typeof(string))
            {
                if (String.IsNullOrEmpty(language))
                    return ((IFormattable)value).ToString(parameter as string, null);
                return (value as IFormattable).ToString(parameter as string,
                    new CultureInfo(language));
            }

            return value;
        }

        public object ConvertBack(object value, Type targetType, object parameter, string language)
        {
            return value;
        }
    }
}
```
```