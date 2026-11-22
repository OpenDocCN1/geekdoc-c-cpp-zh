
- The First Program Project 39
- The Project editor 39
- The Project navigator 41
- Building and Running Your Application 44
- Building an app 46
- All that stuff in main.m 47
- Customizing Xcode to Your Liking 50
- Getting to Know the Xcode Text Editor 53
- Accessing the Documentation 54
- Quick Help 54
- The header file for a symbol 55
- Accessing Quick Help 55
- Help menu 56
- Find 58
- On the Web 60
- Working with the Examples 61

## Chapter 3: The Object in Objective-C 63

- Not All Modules Are Created Equal 64
- Understanding How Objects Behave 65
- Seeing the Concepts in Action 67
- Encapsulation 67
- Polymorphism 69
- Reusable Code 70

## Part II: Speaking the Language of Objective-C 71

## Chapter 4: Language and Programming Basics 73

- It All Comes Down to Your Statements 73
- Syntax 75
- Semantics 75
- Understanding How Variables Work 75
- Data types 76
- Identifier 78
- Initialization 79
- Giving Instructions with Operators 80
- Really learning how operators (and everything else) work in Objective-C 80
- Using arithmetic operators 81
- Back to variables — floats 89
- Bitwise operators 92
- Compound assignment operators 93
- Increment and decrement operators 95
- Comma operator 96
- Cast operator 97
- sizeof operator 97
- Making Logical Decisions in Your Code 99
- Boolean types 99
- Relational and equality operators 103
- Logical operators 103
- Conditional operator 104
- Accessing Data with Pointers 105
- Using Constants 106
- Declared constants (const) 107
- Defined constants (#define) 108
- Knowing the Objective-C Reserved Words 109
- Congratulations 110

## Chapter 5: Functions and Data Structures 111

- Thinking about an Application 111
- Defining and Declaring Data Structures 116
- Using Defined Data Types 119
- Writing Functions 122
- Scope of variables 130
- Unions 132
- Enumerations (enum) 133
- Declaring Function Prototypes 134
- Extending the Functionality of a Program 136
- Thinking about Extensibility and Enhanceability 142

## Chapter 6: Adding a Little More Class to Your Program 145

- Grasping Objects and Their Classes 145
- Moving from Functions and Global Data to Objects and Classes 146
- Creating the Interface 148
- Declaring the class interface 149
- Scoping instance variables 155
- The Implementation — Coding the Methods 156
- Adding the implementation compiler directive 156
- Defining the creation budget: method 157
- Defining the rest of the methods 158
- Exploring the Program Logic 159
- Coding the functionality in the main function 160
- Building and running the application 164
- Extending the program 164
- Spreading the Wealth across Files 165
- Knowing the Naming Conventions 172
- Using id and nil 173

## Chapter 7: Objects Objects Everywhere 175

- Replacing Numbers with Objects 176
- Revisiting the documentation 178
- Using an NSNumber as an argument 180
- Taking Advantage of Array Objects 181
- Container classes 182
- TipToeing through an array 184
- Adding mutable arrays 186
- Working with fixed arrays 189
- Using C Arrays 190
- Expanding to multidimensional arrays 191
- Finishing up with the main function 192

## Chapter 8: Using the Debugger 193

- Identifying the Usual Suspects 193
- Catching syntax errors 194
- Fixing it with Live Issues and Fix-It 196
- Crashing with runtime errors 197
- Dealing with logic errors 198
- Using the Debugger 200
- Using Breakpoints 204
- Using the Static Analyzer 207

## Chapter 9: Using Control Statements and Loops 211

- Creating Transaction Objects 212
- Managing all those objects 213
- Adding the Transaction class 213
- Using switch Statements 216
- Using Statements to Repeat Instructions 220
- The for loop 221
- The while loop 223
- The do while loop 225
- Adding Loops to Your Program 226
- Building the New Application 229
- Taking the Leap: Jump Statements 230
- Knowing the Problems with switch Statements 231

## Part III: Walking the Object-Oriented Walk 233

## Chapter 10: Basic Inheritance 235

- Replacing a Control Structure with Polymorphism 236
- How inheritance works 238
- Knowing what inheritance enables you to do 240
- Using Inheritance effectively 241
- Implementing Inheritance in a Program 242
- Creating the Transaction superclass 242
- Adding the files for the new subclasses 245
- Implementing the new subclasses 246
- Modifying main to use the new classes 248
- Considering Polymorphism and Inheritance 252

## Chapter 11: Encapsulating Objects 255

- Getting to Know the Model-View-Controller (MVC) Pattern 255
- Implementing the MVC Pattern 257
- Get out of main 258
- Get into main 259
- Creating a New Project 260
- Creating the Destination Class 263
- Designing the destination 264
- Implementing the methods 265
- Modifying the Budget class 267
- Removing UI type functionality from the Transaction objects 269
- Coding the New main 271
- Yes, Another Two Steps Forward and One Step Back 274

## Chapter 12: The Birth of an Object 275

- Allocating Objects 275
- Initializing Objects 276
- Invoking the superclass's init method 278
- Initializing instance variables 280
- Returning self 281
- The Designated Initializer 287

## Chapter 13: Getting a Handle on Memory Management 289

- Raising and Terminating Responsible Objects 290
- Understanding the object life cycle 291
- Understanding Reference Counting 292
- Managing memory, retro-style 292
- Using ARC 296
- Rule 1: Do not send retain, release, or autorelease messages to your objects 297
- Rule 2: Do not store pointers to Objective-C objects in C structures (structs) 298
- Rule 3: Inform the compiler about ownership when using Core Foundation-type objects 299
- Rule 4: Use the @autoreleasepool keyword 299
- Rule 5: Follow the naming conventions 299
- Converting Non-ARC Code to ARC 300
