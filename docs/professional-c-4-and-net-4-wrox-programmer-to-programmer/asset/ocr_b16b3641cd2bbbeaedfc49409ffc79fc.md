This section looks at the following issues and considerations with using the `System.Globalization` namespace:

+   - Unicode issues
+   - Cultures and regions
+   - An example showing all cultures and their characteristics
+   - Sorting

# Unicode Issues

A Unicode character has 16 bits, so there is room for 65,536 characters. Is this enough for all languages currently used in information technology? In the case of the Chinese language, for example, more than 80,000 characters are needed. However, Unicode has been designed to deal with this issue. With Unicode you have to differentiate between base characters and combining characters. You can add multiple combining characters to a base character to build up a single display character or a text element.

Take, for example, the Icelandic character Ogon. Ogon can be combined by using the base character 0x006F (Latin small letter o) and the combining characters 0x0328 (combining Ogon) and 0x0304 (combining Macron) as shown in Figure 22-1. Combining characters are defined within ranges from 0x0300 to 0x0345. For American and European markets, predefined characters exist to facilitate dealing with special characters. The character Ogon is also defined by the predefined character 0x01ED.

For Asian markets, where more than 80,000 characters are necessary for Chinese alone, such predefined characters do not exist. In Asian languages, you always have to deal with combining characters. The problem is getting the right number of display characters or text elements, and getting to the base characters instead of the combined characters. The namespace `System.Globalization` offers the class `StringInfo`, which you can use to deal with this issue.

![](bbox=[0.6, 0.43, 0.9, 0.5])

The following table lists the static methods of the class `StringInfo` that help in dealing with combined characters.

| METHOD | DESCRIPTION |
| :--- | :--- |
| GetNextTextElement() | Returns the first text element (base character and all combining characters) of a specified string |
| GetTextElementEnumerator() | Returns a `TextElementEnumerator` object that allows iterating all text elements of a string |
| ParseCombiningCharacters() | Returns an integer array referencing all base characters of a string |

> A single display character can contain multiple Unicode characters. To address this issue, when you write applications that support international markets, don't use the data type `char`; use `string` instead. A string can hold a text element that contains both base characters and combining characters, whereas a `char` cannot.

# Cultures and Regions

The world is divided into multiple cultures and regions, and applications have to be aware of these cultural and regional differences. A culture is a set of preferences based on a user's language and cultural habits. RFC 1766 (www.ietf.org/rfc/rfc1766.txt) defines culture names that are used worldwide, depending on a language and a country or region. Some examples are en-AU, en-CA, en-GB, and en-US for the English language in Australia, Canada, the United Kingdom, and the United States, respectively.