Different cultures have diverging calendars and use different number and date formats; and sorting strings may lead to various results because the order of A-Z is defined differently based on the culture. To make usable applications for global markets, you must globalize and localize them.

This chapter covers the globalization and localization of .NET applications. Globalization is about internationalizing applications: preparing applications for international markets. With globalization, the application supports number and date formats that vary according to culture, calendars, and so on. Localization is about translating applications for specific cultures. For translations of strings, you can use resources such as .NET resources or WPF resource dictionaries.

.NET supports the globalization and localization of Windows and web applications. To globalize an application, you can use classes from the namespace System.Globalization; to localize an application, you can use resources supported by the namespace System.Resources.

# NAMESPACE SYSTEM.GLOBALIZATION

The System.Globalization namespace holds all the culture and region classes necessary to support different date formats, different number formats, and even different calendars that are represented in classes such as GregorianCalendar, HebrewCalendar, JapaneseCalendar, and so on. By using these classes, you can display different representations according to the user's locale.

This section looks at the following issues and considerations when using the System.Globalization namespace:

+   - Unicode issues
+   - Cultures and regions
+   - An example showing all cultures and their characteristics
+   - Sorting

# Unicode Issues

A Unicode character has 16 bits, so there is room for 65,536 characters. Is this enough for all languages currently used in information technology? In the case of the Chinese language, for example, more than 80,000 characters are needed. Fortunately, Unicode has been designed to deal with this issue. With Unicode you must differentiate between base characters and combining characters. You can add multiple combining characters to a base character to build a single display character or a text element.

Take, for example, the Icelandic character Ogonek. Ogonek can be combined by using the base character 0x006F (Latin small letter o), and the combining characters 0x0328 (combining Ogonek), and 0x0304 (combining Macron), as shown in Figure 27-1. Combining characters are defined within ranges from 0x0300 to 0x0345. For Asian markets, where more than 80,000 characters are needed to facilitate dealing with special characters, the character Ogonek is also defined by the predefined character 0x01ED.

![](bbox=[0.62, 0.66, 0.9, 0.75])

For Asian markets, where more than 80,000 characters are necessary for Chinese alone, such predefined characters do not exist. In Asian languages, you always have to deal with combining characters. The problem is getting the right number of display characters or text elements and getting the base characters instead of the combined characters. The namespace System.Globalization offers the class StringInfo, which you can use to deal with this issue.

The following table lists the static methods of the class StringInfo that help in dealing with combined characters.