| OBJECTIVE-C | APPLIES TO... | C# | DESCRIPTION |
| :--- | :--- | :--- | :--- |
| @synthesize | Properties | None | Found in the class implementation file, @synthesize tells the compiler to automatically generate the getters and setters for a property. In C#, this is done on a case-by-case basis (property PropertyName { get; set; } ). |
| @throw | Exception Handling | throw | Functionally equivalent. |
| @try | Exception Handling | try | Functionally equivalent. |

# Data Types

For the most part, the C# equivalent to a data type in an Objective-C application will be obvious either by name or context. Objective-C actually adds very little on top of C. Most of the differences are in Cocoa, and it's fairly easy to determine the C# equivalents of those types as well (NSArray can be represented as a List, an NSDictionary as a Dictionary, and so on).

Where things get confusing is when you encounter an Objective-C type that has no C# counterpart or for which C already seemed to have a perfectly good data type.

Table 14-3 is for those times.

# TABLE 14-3: Unknown Data Types in Objective-C and C#

| OBJECTIVE-C | C# | EXPLANATION (IF NEEDED) |
| :--- | :--- | :--- |
| BOOL | bool | |
| IBAction | None | Used by Interface Builder to connect UI component “events” to Objective-C methods. |
| IBOutlet | None | Used by Interface Builder to connect UI components to local instance variables in Objective-C classes. |
| id | var/object | The go-anywhere-and-do-anything generic pointer. |
| nil | null | |
| NO | false | |
| YES | true | |