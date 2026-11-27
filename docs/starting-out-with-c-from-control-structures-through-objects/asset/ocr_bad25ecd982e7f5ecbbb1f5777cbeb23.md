# Using a Class You Already Know

Before we go any further, let's review the basics of a class that you have already learned something about the string class. First, recall that you must have the following #include directive in any program that uses the string class:

```
#include <string>
```

This is necessary because the string class is declared in the string header file. Next, you can define a string object with a statement such as

```
string cityName;
```

This creates a string object named cityName. The cityName object is an instance of the string class.

Once a string object has been created, you can store data in it. Because the string class is designed to work with the assignment operator, you can assign a string literal to a string object. Here is an example:

```
cityName = "Charleston";
```

After this statement executes, the string "Charleston" will be stored in the cityName object. "Charleston" will become the object's data.

The string class specifies numerous member functions that perform operations on the data that a string object holds. For example, it has a member function named length, which returns the length of the string stored in a string object. The following code demonstrates:

```
string cityName;        // Create a string object named cityName
int strSize;            // To hold the length of a string
cityName = "Charleston"; // Assign "Charleston" to cityName
strSize = cityName.length(); // Store the string length in strSize
```

The last statement calls the length member function, which returns the length of a string. The expression cityName.length() returns the length of the string stored in the cityName object. After this statement executes, the strSize variable will contain the value 10, which is the length of the string "Charleston".

The string class also specifies a member function named append, which appends an additional string onto the string already stored in an object. The following code demonstrates.

```
string cityName;
cityName = "Charleston";
cityName.append(" South Carolina");
```

In the second line, the string "Charleston" is assigned to the cityName object. In the third line, the append member function is called and " South Carolina" is passed as an argument. The argument is appended to the string that is already stored in cityName. After this statement executes, the cityName object will contain the string "Charleston South Carolina".