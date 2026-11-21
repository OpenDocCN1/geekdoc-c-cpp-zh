
## A method that checks if a string contains a valid double value

```
public: bool IsDouble(TextBox^ textBox, String^ name)
{
    String^ s = textBox->Text;
    int decimalCount = 0;
    bool validDouble = true;
    for each (wchar_t c in s)
    {
        if ((c == '0' || c == '1' || c == '2' || // numeric chars
             c == '3' || c == '4' || c == '5' ||
             c == '6' || c == '7' || c == '8' ||
             c == '9' || c == '.') ||
            c == '$' || c == '%' || c == ',' || // formatting chars
            c == ' '))
        {
            validDouble = false;
            break;
        }
        if (c == '.')
        {
            decimalCount++;
        }
    }
    if (validDouble && decimalCount <= 1)
    {
        return true;
    }
    else
    {
        MessageBox::Show(name + " must be a double value.",
                         "Entry Error");
        textBox->Focus();
        return false;
    }
}
```

## A method that strips formatting characters from a numeric string

```
public: String^ Strip(String^ s)
{
    for each (wchar_t c in s)
    {
        if (c == '$' || c == '%' || c == ',' || c == '.')
        {
            int i = s->IndexOf(c);
            s = s->Remove(i, 1);
        }
    }
    return s;
}
```

## Code that calls the two methods shown above

```
double monthlyInvestment = 0;
if (IsDouble(txtMonthlyInvestment, "Monthly Investment"))
{
    monthlyInvestment = Convert::ToDouble(Strip(txtMonthlyInvestment->Text));
}
```

## How to use the StringBuilder class

When you use the String class to create a string, the string has a fixed length and value. In other words, the String class creates strings that are immutable. Then, when you assign a new value to a string variable, the original String object is deleted and it’s replaced with a new String object that contains the new value.

Another way to work with strings, though, is to use the StringBuilder class. Then, you create StringBuilder objects that are mutable so you can add, delete, or replace characters in the objects. This makes it easier to write some types of string-handling routines, and these routines run more efficiently. As a result, you should use the StringBuilder class for string handling routines that append, insert, remove, or replace characters in strings, especially if you’re working with long strings that use significant system resources.

In figure 9-9, you can see some of the most useful properties and methods for working with a string that’s created from the StringBuilder class. As you can see, you can use an index to refer to a character in a StringBuilder object, and you can use the Length property to get the number of characters in a string just as you can with a String object. You can also use the Insert, Remove, and Replace methods with StringBuilder objects. However, instead of returning a new string, these methods change the existing string.

When you use the StringBuilder class, you’ll want to include a using statement for the System::Text namespace that contains it. You code this statement at the start of the class, along with the using statements that are added to the class by default. That way, you can refer to the StringBuilder class without qualifying it with the name of this namespace.

When you create a StringBuilder object, you can code one or two arguments that assign an initial value, an initial capacity, or both. The statements in the second example illustrate how this works. Here, the first statement doesn’t include any arguments, so the StringBuilder object is created with a default capacity of 16 characters and an initial value of an empty string. The second statement creates a StringBuilder object with an initial capacity of 10. The third and fourth statements are similar, but they specify an initial value for the object.

The last example in this figure shows how you can use five methods of the StringBuilder class. Here, the first statement creates a StringBuilder object with an initial capacity of 10, and the second statement appends a 10-character phone number to the object. The third and fourth statements insert periods into the string to format the number. The fifth statement removes the area code and the period that follows it. The sixth statement replaces the remaining period with a hyphen. And the last statement converts the characters stored in the StringBuilder object to a string.

This example also shows how a StringBuilder object automatically increases its capacity when necessary. Here, the StringBuilder object has a capacity of 10 when it’s created, and this capacity remains at 10 until the first period is inserted. Then, to be able to store the 11 characters, the StringBuilder object automatically doubles its capacity to 20.

## The syntax for creating a StringBuilder object

```
StringBuilder^ variableName = gcnew StringBuilder([value[, capacity]]);
```

## Common properties and methods of the StringBuilder class

| Indexer | Description |
|---|---|
| [index] | Gets the character at the specified position. |
| Property | Description |
| Length | Gets the number of characters in the string. |
| Capacity | Gets or sets the number of characters the string can hold. |
| Method | Description |
| Append(string) | Adds the specified string to the end of the string. |
| Insert(index, string) | Inserts the specified string at the specified index in the string. |
| Remove(startIndex, count) | Removes the specified number of characters from the string starting at the specified index. |
| Replace(oldString, newString) | Replaces all occurrences of the old string with the new string. |
| ToString() | Converts the StringBuilder object to a string. |

## A statement that simplifies references to the StringBuilder class

```
using namespace System::Text;
```

## Statements that create and initialize StringBuilder objects

```
StringBuilder^ address1 = gcnew StringBuilder(); // Capacity is 16
StringBuilder^ address2 = gcnew StringBuilder(10); // Capacity is 10
StringBuilder^ phoneNumber1 = gcnew StringBuilder("9775551212"); // Capacity is 16
StringBuilder^ phoneNumber2 = gcnew StringBuilder("9775551212", 10); // Capacity is 10
```

## Code that creates a phone number and inserts dashes

```
StringBuilder^ phoneNumber = gcnew StringBuilder(10); // Capacity is 10
phoneNumber->Append("9775551212"); // Capacity is 10
phoneNumber->Insert(3, " -"); // Capacity is 20
phoneNumber->Insert(7, " -"); // 977.555.1212
phoneNumber->Remove(0, 4); // 555.1212
phoneNumber->Replace(" ", " -"); // 555-1212
lblPhoneNumber->Text = phoneNumber->ToString(); // 555-1212
```

## Description

- Unlike string objects, StringBuilder objects are mutable, which means that they can be changed.
- To refer to the StringBuilder class, you must either qualify it with System::Text or include a using statement for this namespace at the start of the class that uses it.
- The capacity of a StringBuilder object is the amount of memory that’s allocated to it. That capacity is increased automatically whenever necessary. If you don’t set an initial capacity when you create a StringBuilder object, the default is 16 characters.

## How to format numbers, dates, and times

In chapter 4, you learned how to apply standard numeric formats to numbers. Then, earlier in this chapter, you learned how to apply standard formats to dates and times. However, you can also apply custom formatting to numbers, dates, and times.

### How to format numbers

Figure 9-10 shows how to use the Format method of the String class to format numbers. Because this is a static method, you access it directly from the String class rather than from an instance of this class. The result of this method is a string that contains the formatted number.

As you can see in the syntax for this method, the first argument is a string. This string contains the format specifications for the value or values to be formatted. Following this string, you specify one or more values that you want to format. In most cases, you’ll use this method to format a single value.

For each value to be formatted, you code a format specification within the string argument. This specification is divided into three parts. The first part indicates the value to be formatted. Because the values are numbered from zero, you’ll usually code a zero to indicate that the first value is to be formatted. The next part indicates the width of the formatted value along with its alignment. In most cases, you’ll omit this part of the specification.

The third part of the format specification contains the actual format string. This string can contain multiple formats. If only one format is specified, it’s used for all numbers. If two formats are specified, the first is used for positive numbers and zero values, and the second is used for negative numbers. If all three formats are specified, the first is used for positive values, the second is used for negative numbers, and the third is used for zero values.

Each format can consist of one of the standard numeric formatting codes listed in this figure. If, for example, you want to format a number as currency, you can code a statement like the first statement in this figure. Here, the format specification, which is enclosed in braces, indicates that the first value (0) should be formatted with the currency format (c). Then, this specification is enclosed in quotes to indicate that it is a string literal. That way, it can be passed as an argument to the Format method of the String class.

If the standard numeric formatting codes don’t provide the format you want, you can create your own using the custom codes presented in this figure. For instance, the second statement uses these codes to create a custom currency format. Here, the first format indicates that positive numbers and the value 0 should be formatted with a decimal and thousands separators (if appropriate). In addition, the first digit to the left of the decimal point and the first two digits to the right of the decimal are always included, even if they’re zero. The other digits are included only if they’re non-zero.
