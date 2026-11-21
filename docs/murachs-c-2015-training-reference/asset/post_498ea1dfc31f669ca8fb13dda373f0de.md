
## More code examples that work with strings

Figure 9-7 presents some additional string-handling routines. The first four parse the data in strings. The fifth one adds characters to a string. And the sixth one replaces some of the characters in a string with other characters. If you can understand the code in these routines, you should be able to write your own routines whenever needed.

The first routine shows how to parse the first name from a string that contains a full name. Here, the full name is assigned to the fullName variable so you can visualize how the statements that follow work with that name. In practice, though, the name would be entered by a user or read from a file so you wouldn’t know what it was.

To start, this routine uses the Trim method to remove any spaces from the beginning and end of the string that a user may have typed accidentally. Next, the IndexOf method is used to get the position of the first space in the string, which should be between the first name and the middle name or last name. If this method doesn’t find a space in the string, though, it returns a -1. In that case, the if-else statement that follows assigns the entire string to the first name variable. Otherwise, it uses the Substring method to set the first name variable equal to the string that begins at the first character of the string and that has a length that’s equal to the position of the first space.

The second routine in this figure shows how to parse a string that contains an address into the components of the address. In this case, a pipe character (|) separates each component of the address. In addition, the string may begin with one or more spaces followed by a pipe character, and it may end with a pipe character followed by one or more spaces.

To remove the spaces from the beginning and end of the string, this routine also uses the Trim method. Then, it uses the StartsWith and EndsWith methods to determine whether the first or last character in the string is a pipe character. If it is, the Remove method removes that character from the string.

The next three statements use the IndexOf method to determine the index values of the first character for each substring other than the first. (The first substring will start at index 0.) To do that, it determines the index of the next pipe character and then adds 1. After that, the next four statements use these index variables as arguments of the Substring method to return the street, city, state, and zip code substrings. To calculate the length of each substring, this code subtracts the starting index from the ending index and then subtracts 1 from that value. This results in the length of the substring without the pipe character.

The third and fourth routines use the Split method to perform the same operations as the first and second routines. As you can see, the Split method can simplify your code significantly, particularly if the string you’re parsing consists of several elements.

The fifth and sixth routines show how to add hyphens to a phone number and change the hyphens in a date to slashes. To add hyphens, you simply use the Insert method to insert the hyphens at the appropriate index. And to change hyphens to slashes, you use the Replace method.

### Code that parses a first name from a name string

```
string fullName = " Edward C Koop ";
fullName = fullName.Trim();
int firstSpace = fullName.IndexOf(" ");
string firstName = "";
if (firstSpace == -1)
    firstName = fullName;
else
    firstName = fullName.Substring(0, firstSpace); // Edward
```

### Code that parses a string that contains an address

```
string address = " |805 Main Street|Dallas|TX|12345| ";
address = address.Trim();
if (address.StartsWith("|"))
    address = address.Remove(0, 1);
if (address.EndsWith("|"))
    address = address.Remove(address.Length - 1, 1);
int cityIndex = address.IndexOf("|") + 1;
int stateIndex = address.IndexOf("|", cityIndex) + 1;
int zipIndex = address.IndexOf("|", stateIndex) + 1;
string street = address.Substring(0, cityIndex - 1);
string city = address.Substring(cityIndex, stateIndex - cityIndex - 1);
string state = address.Substring(stateIndex, zipIndex - stateIndex - 1);
string zipCode = address.Substring(zipIndex);
```

### Code that uses the Split method to parse the name string

```
string fullName = " Edward C Koop ";
fullName = fullName.Trim();
string[] names = fullName.Split(' ');
string firstName = names[0]; // Edward
```

### Code that uses the Split method to parse the address string

```
address = address.Trim();
if (address.StartsWith("|"))
    address = address.Remove(0, 1);
string[] columns = address.Split('|');
string street = columns[0]; // 805 Main Street
string city = columns[1]; // Dallas
string state = columns[2]; // TX
string zipCode = columns[3]; // 12345
```

### Code that adds hyphens to a phone number

```
string phoneNumber = "9775551212";
phoneNumber = phoneNumber.Insert(3, "-");
phoneNumber = phoneNumber.Insert(7, "-"); // 977-555-1212
```

### Code that replaces the hyphens in a date with slashes

```
string date = "12-27-2015";
date = date.Replace("-", "/"); // 12/27/2015
```

## How to use the Parse and TryParse methods to validate numeric entries

In chapter 4, you learned how to use the Parse and TryParse methods to convert a string to another data type. You also learned that when you convert a string to a numeric data type, these methods only recognize standard numeric characters. Now, you'll learn how to use the Parse and TryParse methods to validate a numeric user entry by specifying the exact characters you want to allow. To do that, you use the syntax of these methods shown in figure 9-8.

Here, you can see that in addition to the string that's specified for the first argument of the Parse method, you can code one or more styles for the second argument. To do that, you use the members of the NumberStyles enumeration. This figure lists the most common members of this enumeration for working with decimal values.

The first eight members in this list provide for specific characters, like a $ sign or a decimal point. When you use one of these members, only numeric digits and the character specified by the member will be allowed. If you use the AllowCurrencySymbol member, for example, only numeric digits and a $ sign will be allowed. If the user enters any other characters, an exception will occur.

Because of that, you'll usually want to use one of the next two members since they represent a composite of some or all of the first eight members. If you use the Currency member as shown in the first example in this figure, the user will be able to enter any of the characters provided by the first eight members. And if you use the Number member, the user will be able to enter all of these characters except for a $ sign and parentheses.

Another way to provide for more than one type of character is to combine two or more members as shown in the second example in this figure. As you can see, you combine members by coding a pipe character between them. (In case you're not familiar with the pipe character, it's available from the same key as the backslash key on your keyboard.) In this case, the user will be able to enter both a $ sign and a decimal point.

Notice that this example uses the TryParse method instead of the Parse method. When you specify styles with this method, you also have to include a format provider as the third argument. The format provider specifies culture-specific parsing information. In most cases, you'll use the CurrentCulture property of the CultureInfo class for this argument as shown here.

### The syntax of the Parse and TryParse methods for validating decimal values

```
Parse(string, style1[ | style2]...)
TryParse(string, style1[ | style2]..., formatProvider, result)
```

### Common members of the NumberStyles enumeration for decimal values

| Member | Characters allowed |
| :--- | :--- |
| AllowCurrencySymbol | Digits and a $ sign |
| AllowDecimalPoint | Digits and a decimal point |
| AllowLeadingWhiteSpace | Digits and leading whitespace |
| AllowTrailingWhiteSpace | Digits and trailing whitespace |
| AllowLeadingSign | Digits and a leading sign |
| AllowTrailingSign | Digits and a trailing sign |
| AllowParentheses | Parentheses around the digits to indicate a negative value |
| AllowThousands | Digits and commas used as thousands separators |
| Currency | Digits and all of the characters listed above |
| Number | Digits and all of the characters listed above except for a $ sign and parentheses |
| None | Digits only |

### A Parse method that allows entries with any of the content above

```
decimal invoiceTotal = Decimal.Parse(txtTotal.Text, NumberStyles.Currency);
```

### A TryParse method that allows entries with a $ sign and a decimal point

```
decimal invoiceTotal = 0m;
Decimal.TryParse(txtTotal.Text,
NumberStyles.AllowCurrencySymbol | NumberStyles.AllowDecimalPoint),
CultureInfo.CurrentCulture, out invoiceTotal);
```

### Description

- By default, commas, a decimal point, and leading and trailing spaces are allowed in a decimal value when you use the Parse or TryParse method.
- If you want to restrict the characters that can be entered or if you want to allow additional characters, you can use the second argument of the Parse or TryParse method. Then, if any other characters are entered, an exception will occur.
- To indicate the characters that are allowed, you use the members of the NumberStyles enumeration. You can combine two or more members of this enumeration by coding a pipe character (|) between them as shown in the second example above.
- The Parse and TryParse methods remove any of the specified characters from the string that aren’t allowed by the numeric data type before the value is assigned to that data type.
- When you use this syntax of the TryParse method, you also have to include a format provider that specifies culture-specific parsing information. In most cases, you’ll code this argument as shown above.
- The NumberStyles enumeration is in the System.Globalization namespace.
