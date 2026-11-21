# Code that parses a first name from a name string

```
String fullName = " Edward C Koop ";    // " Edward C Koop "
fullName = fullName->Trim();            // "Edward C Koop"
int firstSpace = fullName->IndexOf(" "); // 6
String firstName = "";
if (firstSpace == -1)
    firstName = fullName;
else
    firstName = fullName->Substring(0, firstSpace); // Edward
```

# Code that parses a string that contains an address

```
String address = " 805 Main Street|Dallas|TX|12345 ";
address = address->Trim();
if (address->StartsWith(" "))
    address = address->Remove(0, 1);
if (address->EndsWith(" "))
    address = address->Remove(address->Length - 1, 1);
int cityIndex = address->IndexOf("|") + 1;
int stateIndex = address->IndexOf("|", cityIndex) + 1;
int zipIndex = address->IndexOf("|", stateIndex) + 1;
String street = address->Substring(0, cityIndex - 1);
String city = address->Substring(cityIndex, stateIndex - cityIndex - 1);
String state = address->Substring(stateIndex, zipIndex - stateIndex - 1);
String zipCode = address->Substring(zipIndex);
```

# Code that uses the Split method to parse the name string

```
String fullName = " Edward C Koop ";
fullName = fullName->Trim();
array<String^>^ names = fullName->Split(' ');
String firstName = names[0];    // Edward
```

# Code that uses the Split method to parse the address string

```
address = address->Trim();
if (address->StartsWith(" "))
    address = address->Remove(0, 1);
array<String^>^ columns = address->Split('|');
String street = columns[0];    // 805 Main Street
String city = columns[1];    // Dallas
String state = columns[2];    // TX
String zipCode = columns[3];    // 12345
```

# Code that adds hyphens to a phone number

```
String phoneNumber = "9775551212";
phoneNumber = phoneNumber->Insert(3, "-");
phoneNumber = phoneNumber->Insert(7, "-");    // 977-555-1212
```

# Code that replaces the hyphens in a date with slashes

```
String date = "12-27-2009";
date = date->Replace("-", "/");    // 12/27/2009
```