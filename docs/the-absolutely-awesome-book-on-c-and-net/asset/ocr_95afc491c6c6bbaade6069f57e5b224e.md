property on a thread if that thread never processes user-facing strings, or by specifying the desired culture for each operation.

The most obvious operations affected by culture settings, are formatting of dates and numeric values. When the ToString method is called on a value without a culture specified, the CurrentCulture is used (the samples in this chapter assume 'en-US' locale settings are in use):

```
```csharp
var date = new DateTime(2018, 9, 1);
var enDate = date.ToString("d"); // = "9/1/2018"
```
```

A different culture can be passed to the method to format the date differently:

```
```csharp
var slCulture = CultureInfo.GetCultureInfo("sl-SI");
var slDate = date.ToString("d", slCulture); // = "1. 09. 2018"
```
```

The same approach can be used for numeric values. Although there is less variety in how the values are formatted, the differences are still important:

```
```csharp
var pi = 3.14;
var enPi = pi.ToString(); // = "3.14"
var slPi = pi.ToString(slCulture); // = "3,14"
```
```

Of course, a fixed culture can also be specified when the string.Format method is used for composite formatting. The same culture will be used for formatting all the values injected into the format string:

```
```csharp
var temperature = 21.5;
var timestamp = new DateTime(2018, 9, 1, 16, 15, 30);
var formatString = "Temperature: {0} °C at {1}";
var enFormatted = string.Format(formatString, temperature, timestamp);
// = "Temperature: 21.5 °C at 9/1/2018 4:15:30 PM"
var slFormatted = string.Format(slCulture, formatString, temperature, timestamp);
// = "Temperature: 21,5 °C at 1. 09. 2018 16:15:30"
```
```

Just like culture settings affect the formatting of dates and numeric values, they also affect the parsing of those values from a string. The same input string can be parsed very differently depending on what culture is in use: