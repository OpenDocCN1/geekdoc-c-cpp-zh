
## Program 4-27 (continued)

```
// Display the monthly charges
cout << fixed << showpoint << setprecision(2);
cout << "The total charges are $" << charges << endl;
}
else if (choice == 4)
{
cout << "The valid choices are 1 through 4.\n";
cout << "Run the program again and select one of these.\n";
}
return 0;
}
```

## Program Output with Example Input Shown in Bold

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 2[Enter]
For how many months? 6[Enter]
The total charges are $360.00

## Program Output with Different Example Input Shown in Bold

Health Club Membership Menu

1. Standard Adult Membership
2. Child Membership
3. Senior Citizen Membership
4. Quit the Program

Enter your choice: 5[Enter]
The valid choices are 1 through 4.
Run the program again and select one of these.

## Checkpoint

### 4.37 Explain why you cannot convert the following if/else if statement into a switch statement.

if (temp == 100)
    x = 0;
else if (population > 1000)
    x = 1;
else if (rate < .1)
    x = -1;

### 4.38 What is wrong with the following switch statement?

```
switch (temp)
{
   case temp < 0 : cout << "Temp is negative.\n";
                   break;
   case temp == 0: cout << "Temp is zero.\n";
                   break;
   case temp > 0 : cout << "Temp is positive.\n";
                   break;
}
```

### 4.39 What will the following program segment display?

```
int funny = 7, serious = 15;
funny = serious * 2;
switch (funny)
{  case 0 :  cout << "That is funny.\n";
             break;
   case 30: cout << "That is serious.\n";
            break;
   case 32: cout << "That is seriously funny.\n";
            break;
   default: cout << funny << endl;
}
```

### 4.40 Complete the following program segment by writing a switch statement that displays "one" if the user enters 1, "two" if the user enters 2, and "three" if the user enters 3. If a number other than 1, 2, or 3 is entered, the program should display an error message.

```
cout << "Enter one of the numbers 1, 2, or 3: ";
cin >> userNum;
// Write the switch statement here.
```

### 4.41 Rewrite the following program segment using a switch statement instead of the if/else if statement.

```
int selection;
cout << "Which formula do you want to see?\n\n";
cout << "1. Area of a circle\n";
cout << "2. Area of a rectangle\n";
cout << "3. Area of a cylinder\n"
cout << "4. None of them!\n";
cin >> selection;
if (selection == 1)
   cout << "Pi times radius squared\n";
else if (selection == 2)
   cout << "Length times width\n";
else if (selection == 3)
   cout << "Pi times radius squared times height\n";
else if (selection == 4)
   cout << "Well okay then, good-bye!\n";
else
   cout << "Not good with numbers, eh?\n";
```

## 4.13 Enumerated Data Types

CONCEPT: An enumerated data type in C++ is a programmer-defined data type whose legal values are a set of named integer constants.

So far we have used data types that are built into the C++ language, such as int and double, and object types, like string, which are provided by C++ classes. However, C++ also allows programmers to create their own data types. An enumerated data type is a programmer-defined data type whose only legal values are those associated with a set of named integer constants. It is called an enumerated type because the named constants are enumerated, or listed, as part of the definition of the data type. Here is an example of an enumerated-type declaration.

```
enum Roster { Tom, Sharon, Bill, Teresa, John };
```

This creates a data type named Roster. Because the word enum is a C++ key word, it must be in lowercase. However, notice that the data type name itself begins with a capital letter. Although this is not required, most programmers do capitalize this name. The named integer constants associated with the Roster data type are called enumerators. A variable of the Roster data type may only have one of the values associated with these enumerators. But what are their values? By default, the compiler sets the first enumerator to 0, the next one to 1, and so on. In our example then, the value of Tom would be 0, the value of Sharon would be 1, and so forth. The final enumerator, John, would have the value 4. Later in this section you will learn how to associate different values with these named constants if you wish.

It is important to realize that the example enum statement does not actually create any variables. It just defines the data type. It says that when we later create variables of this data type, this is what they will look like—integers whose values are limited to the integers associated with the symbolic names in the enumerated set. The following statement shows how a variable of the Roster data type would be defined.

```
Roster student;
```

The form of this statement is like any other variable definition: first the data type name, then the variable name. Notice that the data type name is Roster, not enum Roster.

Now that the student variable has been created, it can be assigned a value, like this:

```
student = Sharon;
```

The value of the variable could then be tested like this:

```
if (student == Sharon)
```

Notice in these two examples that there are no quotation marks around Sharon because it is a named constant, not a string literal.

Even though the values in an enumerated data type are actually stored as integers, you cannot always substitute the integer value for the symbolic name. For example, we could not have assigned Sharon as the value of student like this:

```
student = 1; // Error!
```

You can, however, test an enumerated variable by using an integer value instead of a symbolic name. For example, the following two if statements are equivalent.

```
if (student == Bill)
if (student == 2)
```

You can also use relational operators to compare two enumerated variables. For example, the following if statement determines if the value stored in student1 is less than the value stored in student2:

```
if (student1 < student2)
```

If student1 equals Bill and student2 equals John, this statement would be true. However, if student1 equals Bill and student2 equals Sharon, the statement would be false.

As mentioned earlier, the symbols in the enumeration list are assigned the integer values 0, 1, 2, and so forth by default. If this is not appropriate, you can specify the values to be assigned, as in the following example.

```
enum Department { factory = 1, sales = 2, warehouse = 4 };
```

Remember that if you do assign values to the enumerated symbols, they must be integers. The following value assignments would produce an error.

```
enum Department { factory = 1.0, sales = 2.0, warehouse = 4.0 };
// Error!
```

Although there is no requirement that assigned integer values be placed in ascending order, it is generally considered a good idea to do so.

If you leave out the value assignment for one or more of the symbols, they will be assigned default values, as illustrated by the following two examples.

```
enum Colors { red, orange, yellow = 9, green, blue };
```

In this example, the named constant red will be assigned the value 0, orange will be 1, yellow will be 9, green will be 10, and blue will be 11.

```
enum Rooms { livingroom = 1, den, bedroom, kitchen };
```

In this example, livingroom will be assigned the value 1, den will be 2, bedroom will be 3, and kitchen will be 4.

One purpose of an enumerated data type is that the symbolic names help to make a program self-documenting. However, because these names are not strings, they are for use inside the program only. Using the Roster data type in our example, we see that the following two statements would output a 2, not the name Sharon.

```
Roster topStudent = Sharon;
cout << topStudent;
```

Because the symbolic names of an enumerated data type are associated with integer values, they may be used in a switch statement, as shown in Program 4-28. This program also demonstrates that it is possible to use an enumerated data type without actually creating any variables of that type.
