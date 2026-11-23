
## CREDITS

ACQUISITIONS EDITOR
Paul Reese

PRODUCTION MANAGER
Tim Tate

PROJECT EDITOR
Sara Shlaer

VICE PRESIDENT AND EXECUTIVE GROUP PUBLISHER
Richard Swadley

DEVELOPMENT EDITOR
Susan Cohen

VICE PRESIDENT AND EXECUTIVE PUBLISHER
Barry Pruett

TECHNICAL EDITORS
Alexei Gorkov
Mitchel Sellers

ASSOCIATE PUBLISHER
Jim Minatel

PRODUCTION EDITOR
Kathleen Wisor

PROJECT COORDINATOR, COVER
Lynsey Stanford

COPY EDITORS
Tricia Liebig
Foxxe Editorial Services

PROOFREADER
Word One New York

EDITORIAL DIRECTOR
Robyn B. Siesky

INDEXER
Robert Swanson

EDITORIAL MANAGER
Mary Beth Wakefield

COVER DESIGNER
Michael E. Trent

MARKETING MANAGER
David Mayhew

COVER IMAGE
© Punchstock/Corbis

## ACKNOWLEDGMENTS

**THANKS TO ALL AT WILEY** for your patience when I started working later on the book than I had expected and planned. Special thanks to Sara Shafer who was of great support with the time pressure and the change of the Wrox style. Similar to the authors, she worked many weekends to get the book out on time. Many thanks!

—CHRISTIAN NAGEL

**THANKS TO SARA SHLAER**, Paul Reese, and Jim Minatel for the opportunity to work on such a great book, and to the technical editors, Alexei Gorkov and Mitchel Sellers, for their excellent work. In addition to my co-authors, I would like to thank my family for putting up with all the writing. Thank you Tuija, Sofia, Henri, and Kalle!

—BILL EVJEN

**I WOULD LIKE TO THANK** Sara Shafer, Paul Reese, and the rest of the team at Wrox for all the help they provided. I would also like to thank my wife and son for putting up with the nights and weekends lost to the computer. They are my inspiration.

—JAY GLYNN

**THANKS TO ALL AT WILEY** for their support and assistance on this project, as well as their understanding and flexibility in dealing with an author who never seems to have enough time to write. Special thanks to Sara Shlaer — one of the best and friendliest editors I've had the pleasure to work with. Also, thanks to friends, family, and work colleagues for understanding why I haven't had time for much socializing lately, and to donna, as always, for all her support and for putting up with all the late nights.

—KARLI WATSON

## CONTENTS

## INTRODUCTION

## PART I: THE C# LANGUAGE

## CHAPTER 1: .NET ARCHITECTURE

- The Relationship of C# to .NET 3
- The Common Language Runtime 4
- Platform Independence 4
- Performance Improvement 4
- Language Interoperability 5
- A Closer Look at Intermediate Language 6
- Support for Object Orientation and Interfaces 7
- Distinct Value and Reference Types 8
- Strong Data Typing 8
- Error Handling with Exceptions 13
- Use of Attributes 13
- Assemblies 14
- Private Assemblies 14
- Shared Assemblies 15
- Reflection 15
- Parallel Programming 15
- .NET Framework Classes 16
- Namespaces 17
- Creating .NET Applications Using C# 17
- Creating ASP.NET Applications 17
- Creating Windows Forms 19
- Using the Windows Presentation Foundation (WPF) 19
- Windows Controls 19
- Windows Services 20
- Windows Communication Foundation 20
- Windows Workflow Foundation 20
- The Role of C# in the .NET Enterprise Architecture 20
- Summary 21

## CHAPTER 2: CORE C# 23

- Your First C# Program 23
  - The Code 24
  - Compiling and Running the Program 24
  - A Closer Look 25
- Variables 26
  - Initialization of Variables 27
  - Type Inference 28
  - Variable Scope 29
  - Constants 31
- Predefined Data Types 31
  - Value Types and Reference Types 31
  - CTS Types 33
  - Predefined Value Types 33
  - Predefined Reference Types 35
- Flow Control 37
  - Conditional Statements 37
  - Loops 40
  - Jump Statements 43
- Enumerations 44
- Namespaces 45
  - The using Directive 46
  - Namespace Aliases 47
- The Main() Method 48
  - Multiple Main() Methods 48
  - Passing Arguments to Main() 49
- More on Compiling C# Files 50
- Console I/O 51
- Using Comments 53
  - Internal Comments within the Source Files 53
  - XML Documentation 53
- The C# Preprocessor Directives 55
  - #define and #undef 55
  - #if, #elif, #else, and #endif 56
  - #warning and #error 57
  - #region and #endregion 57
  - #line 57
  - #pragma 58
- C# Programming Guidelines 58
  - Rules for Identifiers 58
  - Usage Conventions 59
- Summary 64

## CHAPTER 3: OBJECTS AND TYPES 65

- Classes and Structs 65
- Classes 66
- Data Members 66
- Function Members 67
- readonly Fields 78
- Anonymous Types 79
- Structs 80
- Structs Are Value Types 81
- Structs and Inheritance 82
- Constructors for Structs 82
- Partial Classes 82
- Static Classes 84
- The Object Class 84
- System.Object Methods 84
- The ToString() Method 85
- Extension Methods 86
- Summary 87

## CHAPTER 4: INHERITANCE 89

- Types of Inheritance 89
- Implementation Versus Interface Inheritance 89
- Multiple Inheritance 90
- Structs and Classes 90
- Implementation Inheritance 90
- Virtual Methods 91
- Hiding Methods 92
- Calling Base Versions of Functions 93
- Abstract Classes and Functions 93
- Sealed Classes and Methods 94
- Constructors of Derived Classes 94
- Modifiers 99
- Visibility Modifiers 99
- Other Modifiers 99
- Interfaces 100
- Defining and Implementing Interfaces 101
- Derived Interfaces 104
- Summary 105

## CHAPTER 5: GENERICS 107

- Generics Overview 107
- Performance 108
- Type Safety 109
- Binary Code Reuse 109
- Code Bloat 109
- Naming Guidelines 110
- Creating Generic Classes 110
- Generics Features 113
- Default Values 114
- Constraints 114
- Inheritance 117
- Static Members 117
- Generic Interfaces 118
- Covariance and Contra-variance 118
- Covariance with Generic Interfaces 119
- Contra-Variance with Generic Interfaces 120
- Generic Structs 121
- Generic Methods 123
- Generic Methods Example 124
- Generic Methods with Constraints 125
- Generic Methods with Delegates 126
- Generic Methods Specialization 126
- Summary 128

## CHAPTER 6: ARRAYS AND TUPLES 129

- Simple Arrays 129
- Array Declaration 129
- Array Initialization 130
- Accessing Array Elements 130
- Using Reference Types 131
- Multidimensional Arrays 132
- Jagged Arrays 133
- Array Class 134
- Creating Arrays 134
- Copying Arrays 135
- Sorting 136
- Arrays as Parameters 139
- Array Covariance 139
- ArraySegment<T> 140
- Enumerations 140
- IEnumerator Interface 141
- foreach Statement 141
- yield Statement 142
- Tuples 146
- Structural Comparison 147
- Summary 149

## CHAPTER 7: OPERATORS AND CASTS 151

- Operators 151
- Operator Shortcuts 153
- Operator Precedence 157
- Type Safety 157
- Type Conversions 158
- Boxing and Unboxing 161
- Comparing Objects for Equality 162
- Comparing Reference Types for Equality 162
- Comparing Value Types for Equality 163
- Operator Overloading 163
- How Operators Work 164
- Operator Overloading Example: The Vector Struct 165
- Which Operators Can You Overload? 171
- User-Defined Casts 172
- Implementing User-Defined Casts 173
- Multiple Casting 179
- Summary 182

## CHAPTER 8: DELEGATES, LAMBDAS, AND EVENTS 183

- Delegates 183
- Declaring Delegates 184
- Using Delegates 185
- Simple Delegate Example 188
- Action<T> and Func<T> Delegates 190
- BubbleSorter Example 190
- Multicast Delegates 193
- Anonymous Methods 196
- Lambda Expressions 197
- Parameters 198
- Multiple Code Lines 198
- Variables Outside of the Lambda Expression 199
- Events 200
- Event Publisher 200
- Event Listener 202
- Weak Events 203
- Summary 205

## CHAPTER 9: STRINGS AND REGULAR EXPRESSIONS 207

- Examining System.String 208
- Building Strings 209
- StringBuilder Members 211
- Format Strings 212
- Regular Expressions 217
- Introduction to Regular Expressions 218
- The RegularExpressionsPlayground Example 219
- Displaying Results 221
- Matches, Groups, and Captures 223
- Summary 224

## CHAPTER 10: COLLECTIONS 225

- Collection Interfaces and Types 225
- Lists 226
- Creating Lists 228
- Read-Only Collections 236
- Queue 236
- Stack 240
- Linked List 241
- Sorted List 246
- Dictionaries 248
- Key Type 248
- Dictionary Example 250
- Lookup 253
- Sorted Dictionary 254
- Sets 255
- Observable Collection 256
- Bit Arrays 258
- BitArray 258
- BitVector32 260
- Concurrent Collections 262
- Performance 264
- Summary 266
