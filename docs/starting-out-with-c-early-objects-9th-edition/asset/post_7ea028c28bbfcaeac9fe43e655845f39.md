
### Program 7-15 (continued)

```cpp
/***************************************************************
 * getItemData                                                *
 * This function stores data input by the user in the members of an *
 * InvItem structure variable passed to the function by reference. *
 ***************************************************************/
void getItemData(InvItem &item)
{
   cout << "Enter the part number: ";
   cin >> item.partNum;
   cout << "Enter the part description: ";
   cin.get(); // Move past the '\n' left in the
              // input buffer by the last input.
   getline(cin, item.description);
   cout << "Enter the quantity on hand: ";
   cin >> item.onHand;
   cout << "Enter the unit price: ";
   cin >> item.price;
}
/***************************************************************
 * showItem                                                   *
 * This function displays the data stored in the members of an *
 * InvItem structure variable passed to it as a constant reference. *
 ***************************************************************/
void showItem(const InvItem &item)
{
   cout << fixed << showpoint << setprecision(2) << endl;
   cout << "Part Number : " << item.partNum << endl;
   cout << "Description : " << item.description << endl;
   cout << "Units On Hand : " << item.onHand << endl;
   cout << "Price : $" << item.price << endl;
}
```

### Program Output with Example Input Shown in Bold

Enter the part number: 800[Enter]
Enter the part description: Screwdriver[Enter]
Enter the quantity on hand: 135[Enter]
Enter the unit price: 1.25[Enter]

Part Number : 800
Description : Screwdriver
Units On Hand: 135
Price : $1.25

## Returning a Structure from a Function

A structure variable can also be returned from a function. In this case the return type of the function is the name of the structure. Program 7-15 could have been written to allow the getItemData function to create a local instance of an InvItem structure, place data values into its member variables, and then pass it back to main, instead of receiving it from main as a reference variable. This is what the revised getItemData function would look like.

```cpp
/*************************************************************
* getItemData
* This function stores data input by the user in the members
* of a local InvItem structure variable and then returns it.
*************************************************************/
InvItem getItemData()
{
   InvItem item;     // Create a local InvItem variable
                     // to hold data until it can be returned.
   cout << "Enter the part number: ";
   cin >> item.partNum;
   cout << "Enter the part description: ";
   cin.get();     // Move past the '\n' left in the
                  // input buffer by the last input.
   getline(cin, item.description);
   cout << "Enter the quantity on hand: ";
   cin >> item.onHand;
   cout << "Enter the unit price: ";
   cin >> item.price;
   return item;
}
```

And here is how it would be called from main.

```cpp
   part = getItemData();
```

This version of Program 7-15 can be found in the Chapter 7 programs folder on the book's companion website as pr7-15B.cpp.

> NOTE: In Chapter 6 you learned that C++ only allows you to return a single value from a function. However, classes and structures provide a way around this limitation. Even though they may have several members, each instance of a class or structure is technically a single object. By packaging multiple values inside a class or structure, you can return as many values as you need from a function.

## Checkpoint

Use the following structure declaration to answer the questions in this section.

```cpp
struct Rectangle
{
   int length;
   int width;
};
```

- 7.32 Write a function that accepts the Rectangle structure defined above as its argument and displays the structure's contents on the screen.
-
- 7.33 Write a function that uses a Rectangle structure reference variable as its parameter and stores the user's input in the structure's members.
-
- 7.34 Write a function that returns a Rectangle structure. The function should create a local Rectangle variable, store the user's input in its members, and then return it.

## More about Enumerated Data Types

**CONCEPT:** Enumerated data types can make programs more readable.

In Chapter 4 you were introduced to enumerated data types. These, as you recall, are programmer-defined data types that consist of a set of values known as enumerators, which represent integer constants. In this section we will further explore their use and examine things you can and cannot do with them.

### Declaring an enum Data Type and Defining Variables All in One Statement

The following code uses two lines to declare an enumerated data type and define a variable of the type.

```cpp
enum Car { PORSCHE, FERRARI, JAGUAR };
Car sportsCar;
```

However, C++ allows you to declare an enumerated data type and define one or more variables of the type in the same statement. So the previous code could be written like this:

```cpp
enum Car { PORSCHE, FERRARI, JAGUAR } sportsCar;
```

The following statement declares the Car data type and defines two variables, myCar and yourCar.

```cpp
enum Car { PORSCHE, FERRARI, JAGUAR } myCar, yourCar;
```

### Assigning an Integer to an enum Variable

Even though the enumerators of an enumerated data type are stored in memory as integers, you cannot directly assign an integer value to an enum variable. For example, assume we have a program that contains the following declarations:

```cpp
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
Day today;
```

We could now write the following assignment statement:

```cpp
today = THURSDAY;
```

However, as you learned in Chapter 4, the following statement is illegal and will produce an error message if you try to compile it.

```cpp
today = 3; // Error!
```

When assigning a value to an enum variable, you should use a valid enumerator. However, if circumstances require that you store an integer value in an enum variable, you can do so by casting the integer to the enum data type. Here is an example:

```cpp
today = static_cast<Day>(3);
```

This statement will produce the same results as:
today = THURSDAY;

### Assigning an Enumerator to an int Variable

Although you cannot directly assign an integer value to an enum variable, you can directly assign an enumerator to an integer variable. For example, the following code will work just fine.

```cpp
enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };
int today = THURSDAY;
Day workday = FRIDAY;
int tomorrow = workday;
cout << today << " " << tomorrow << endl;
```

When this code runs it will display 3 4.

### Using Math Operators to Change the Value of an enum Variable

Even though enumerators are really integers and enum variables really hold integer values, you can run into problems when trying to perform math operations with them. For example, look at the following code.

```cpp
Day day1, day2; // Define two Day variables
day1 = TUESDAY; // Assign TUESDAY to day1
day2 = day1 + 1; // ERROR! This will not work
```

The third statement causes a problem because the expression day1 + 1 results in the integer value 2. The assignment operator then attempts to assign the integer value 2 to the enum variable day2. Because C++ cannot implicitly convert an int to a Day, as previously discussed, an error occurs. You can fix this by using a cast as we did above to explicitly convert the result to the Day data type, as shown here:

```cpp
day2 = static_cast<Day>(day1 + 1); // This works
```

### Using Enumerators to Output Values

As you have already seen, sending an enumerator to cout causes the enumerator's integer value to be displayed. For example, assuming we are using the Day type previously described, the following statement displays 0.

```cpp
cout << MONDAY << endl;
```

If you wish to use the enumerator to display a string such as “Monday,” you’ll have to write code that produces the desired string. For example, if workDay is a Day variable that has been initialized to some value, the following switch statement displays the name of a day, based on the value of the variable.
