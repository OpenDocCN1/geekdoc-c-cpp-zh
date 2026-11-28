```
```csharp
var czCulture = CultureInfo.GetCultureInfo("cs-CZ");
var words = new[] { "channel", "double" };
var ordinalSortedSet = new SortedSet<string>(words); // = {
    "channel", "double" }
var cultureSortedSet = new SortedSet<string>(words, StringComparer.
Create(czCulture, ignoreCase: true)); // = { "double", "channel" }
```
```

As I used the Czech locale for the second collection, the order of the two strings was reversed in it. It happens because the Czech language treats the 'ch' sequence as a different letter from C. It is positioned next to the letter H, i.e. several letters after the letter D, therefore it is considered "greater" than D.

There is another common string operation which can behave differently based on the culture in use: the change from lower- to upper-case letters or vice-versa:

```
```csharp
var trCulture = CultureInfo.GetCultureInfo("tr-TR");
var lowerCaseI = "i";
var upperCaseIen = lowerCaseI.ToUpper(); // = "I"
var upperCaseItr = lowerCaseI.ToUpper(trCulture); // = "İ"
```
```

There aren't many languages where these rules are different, but that makes the bugs caused by them even more difficult to detect. Converting a string to upper or lower case is often used for case-insensitive string comparisons. If a fixed culture is not used for the operation, the results might be unexpected.

In the Turkish language, there are two different letters I: one with a dot and one without it. This property is preserved even when changing the case, i.e. the upper-case version of the "i" with a dot will still have a dot. That's different from the behavior in most other languages where the lower-case "i" has a dot and the upper-case one doesn't.