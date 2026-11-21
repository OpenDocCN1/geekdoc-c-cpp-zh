# Common methods for data conversion

| Method | Description |
| :--- | :--- |
| ToString([format]) | A method that converts the value to its equivalent string representation using the specified format. If the format is omitted, the value isn't formatted. |
| Parse(string) | A static method that converts the specified string to an equivalent data value. If the string can't be converted, an exception occurs. |
| TryParse(string, result) | A static method that converts the specified string to an equivalent data value and stores it in the result variable. Returns a true value if the string is converted. Otherwise, returns a false value. |

# Some of the static methods of the Convert class

| Method | Description |
| :--- | :--- |
| ToDecimal(value) | Converts the value to the decimal data type. |
| ToDouble(value) | Converts the value to the double data type. |
| ToInt32(value) | Converts the value to the int data type. |
| ToChar(value) | Converts the value to the char data type. |
| ToBool(value) | Converts the value to the bool data type. |
| ToString(value) | Converts the value to a string object. |

# Conversion statements that use the ToString, Parse, and TryParse methods

```
```csharp
decimal sales = 2574.98m;
string salesString = sales.ToString();    // decimal to string
sales = Decimal.Parse(salesString);       // string to decimal
Decimal.TryParse(salesString, out sales); // string to decimal
```
```

# An implicit call of the ToString method

```
```csharp
double price = 49.50;
string priceString = "Price: $" + price;  // automatic ToString call
```
```

# A TryParse method that handles invalid data

```
```csharp
string salesString = "$2574.98";
decimal sales = 0m;
Decimal.TryParse(salesString, out sales); // sales is 0
```
```

# Conversion statements that use the Convert class

```
```csharp
decimal subtotal = Convert.ToDecimal(txtSubtotal.Text); // string to decimal
int years = Convert.ToInt32(txtYears.Text);             // string to int
txtSubtotal.Text = Convert.ToString(subtotal);          // decimal to string
int subtotalInt = Convert.ToInt32(subtotal);            // decimal to int
```
```

# Description

+   - The ToString, Parse, and TryParse methods are included in all of the data structures.
+   - In some situations where a string is expected, the compiler will automatically call the ToString method.
+   - The Convert class contains static methods for converting all of the built-in types. To see all of the methods of this class, you can look up the Convert class in online help.