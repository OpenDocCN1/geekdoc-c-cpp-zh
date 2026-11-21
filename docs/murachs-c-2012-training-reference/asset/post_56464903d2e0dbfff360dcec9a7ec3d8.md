
## Methods for performing operations on dates and times

| Method | Description |
| :--- | :--- |
| AddDays(days) | Adds the specified numbers of days to a DateTime value and returns another DateTime value. |
| AddMonths(months) | Adds the specified number of months to a DateTime value and returns another DateTime value. |
| AddYears(years) | Adds the specified number of years to a DateTime value and returns another DateTime value. |
| AddHours(hours) | Adds the specified number of hours to a DateTime value and returns another DateTime value. |
| AddMinutes(minutes) | Adds the specified number of minutes to a DateTime value and returns another DateTime value. |
| AddSeconds(seconds) | Adds the specified number of seconds to a DateTime value and returns another DateTime value. |
| Add(timespan) | Adds the specified TimeSpan value to a DateTime value and returns another DateTime value. |
| Subtract(datetime) | Subtracts the specified DateTime value from a DateTime value and returns a TimeSpan value. |

## Statements that perform operations on dates and times

```
DateTime dateTime =
    DateTime.Parse("3/1/2013 13:28"); // 3/1/2013 1:28:00 PM
DateTime dueDate = dateTime.AddMonths(2); // 5/1/2013 1:28:00 PM
dueDate = dateTime.AddDays(60); // 4/30/2013 1:28:00 PM
DateTime runTime = dateTime.AddMinutes(30); // 3/1/2013 1:58:00 PM
runTime = dateTime.AddHours(12); // 3/2/2013 1:28:00 AM
```

## Code that results in a TimeSpan value

```
DateTime currentDate = DateTime.Today; // 1/30/2013
dueDate = DateTime.Parse("2/15/2013"); // 2/15/2013
TimeSpan timeTillDue = dueDate.Subtract(currentDate); // 16:00:00
int daysTillDue = timeTillDue.Days; // 16
```

## A statement that uses the – operator to subtract two dates

```
TimeSpan timeTillDue = dueDate - currentDate; // 16:00:00
```

## An if statement that uses the > operator on DateTime values

```
bool pastDue = false;
if (currentDate > dueDate)
    pastDue = true;
```

### Description

- A TimeSpan value represents a period of time stored as ticks. You can use the Days, Hours, Minutes, and Seconds properties of a TimeSpan value to get portions of that value.
- In addition to the DateTime methods, you can use the +, -, ==, !=, >, >=, <, and <= operators to work with DateTime values.

## How to work with strings

Many types of programs require that you work with the characters within strings. If, for example, a user enters the city, state, and zip code of an address as a single entry, your program may need to divide (or parse) that single string into city, state, and zip code variables. Or, if a user enters a telephone number that includes parentheses and hyphens, you may need to remove those characters so the number can be stored as a 10-digit integer.

When you create a string, you are actually creating a String object from the String class. Then, you can use the properties and methods of the String class to work with the String object. Another alternative, though, is to create StringBuilder objects from the StringBuilder class so you can use the properties and methods of that class to work with strings. In the topics that follow, you’ll learn both ways of working with strings.

### The properties and methods of the String class

Figure 9-5 summarizes some of the properties and methods of the String class that you can use as you work with String objects. When you use these properties and methods, you often need to use an index to refer to a specific character within a string. To do that, you use 0 to refer to the first character, 1 to refer to the second character, and so on. When you refer to a character in a string, you code the index for a string character within brackets. This is the same technique that you use to refer to an element of an array. In fact, it sometimes helps to think of a string as an array of characters.

One method that’s particularly useful for parsing strings is Split. This method returns an array where each element contains a substring of the original string. The argument that you specify for this method identifies the character that’s used to delimit each substring. You’ll see examples of this method in figure 9-7.

### Common properties and methods of the String class

| Indexer | Description |
|---|---|
| [index] | Gets the character at the specified position. |

| Property | Description |
|---|---|
| Length | Gets the number of characters in the string. |

| Method | Description |
|---|---|
| StartsWith(string) | Returns a Boolean value that indicates whether or not the string starts with the specified string. |
| EndsWith(string) | Returns a Boolean value that indicates whether or not the string ends with the specified string. |
| IndexOf(string[, startIndex]) | Returns an integer that represents the position of the first occurrence of the specified string starting at the specified position. If the starting position isn't specified, the search starts at the beginning of the string. If the string isn't found, -1 is returned. |
| LastIndexOf(string[, startIndex]) | Returns an integer that represents the position of the last occurrence of the specified string starting at the specified position. If the starting position isn't specified, the search starts at the end of the string. If the string isn't found, -1 is returned. |
| Insert(startIndex, string) | Returns a string with the specified string inserted beginning at the specified position. |
| PadLeft(totalWidth) | Returns a string that's right-aligned and padded on the left with spaces so it's the specified width. |
| PadRight(totalWidth) | Returns a string that's left-aligned and padded on the right with spaces so it's the specified width. |
| Remove(startIndex, count) | Returns a string with the specified number of characters removed starting at the specified position. |
| Replace(oldString, newString) | Returns a string with all occurrences of the old string replaced with the new string. |
| Substring(startIndex[, length]) | Returns the string that starts at the specified position and has the specified length. If the length isn't specified, all of the characters to the end of the string are returned. |
| ToLower() | Returns a string in lowercase. |
| ToUpper() | Returns a string in uppercase. |
| Trim() | Returns a string with leading and trailing spaces removed. |
| Split(splitCharacters) | Returns an array of strings where each element is a substring that's delimited by the specified character or characters. |

### Description

- You can use an index to access each character in a string, where 0 is the index for the first character, 1 is the index for the second character, and so on.

### Code examples that work with strings

Figure 9-6 shows how to use most of the properties and methods summarized in the last figure. The first example shows how you can use an index to return a character from a string. Then, the second example shows how you can use an index and the Length property in a for loop to insert a space character between each character in the string. The third example performs the same operation as the second example, but it uses a foreach loop instead of a for loop.

The fourth example shows how you can use the StartsWith and EndsWith methods. Here, the first statement checks if the string named chars that was created in the first example starts with the string “abc,” and the second statement checks if this string ends with “abc.” As you can see, the result of the first statement is true, and the result of the second statement is false.

The fifth example shows how to use the IndexOf and LastIndexOf methods. Here, the first statement sets the value of the string. Then, the second and third statements use the IndexOf method to retrieve the index of the first space in the string. The fourth statement uses the same method to return the index of a string of characters. Since the characters don’t exist in the string, this method returns a value of -1. The last statement uses the LastIndexOf method to return the index of the last space in the string.

The sixth example shows how to use the Remove, Insert, and Replace methods to work with the string in the fifth example. Here, the first statement removes the first five characters of the string. In this statement, the first argument specifies the starting index, and the second argument specifies the number of characters to remove. In this case, the number of characters to remove is calculated by adding 1 to the index of the first space, which is 4. Then, the second statement uses the Insert method to insert “, Inc.” at the end of the string. Here, the first argument uses the Length method to set the starting index at the end of the string, and the second argument specifies the string to be inserted. Finally, the third statement uses the Replace method to replace all occurrences of “and” with “And”.

The seventh example shows how to use the Substring, ToUpper, and ToLower methods to make sure a string is lowercase with an initial cap. Here, the second statement returns a substring that contains the first character in the string. To do that, the first argument specifies a starting index of 0 and the second argument specifies a length of 1. Then, to convert the returned substring to uppercase, this statement calls the ToUpper method. The third statement is similar, but it uses the ToLower method to return the remaining characters in the string and convert them to lowercase. The last statement combines the two strings into a single string.

The eighth example shows how to use the = operator to copy one string to another string. Because a string is a reference type, you might think that the second statement would copy the reference to the string object created by the first statement to the second string variable. In this case, however, a new string object is created and the value in the original string is copied to that object. Then, a reference to the new object is assigned to the new string variable.
