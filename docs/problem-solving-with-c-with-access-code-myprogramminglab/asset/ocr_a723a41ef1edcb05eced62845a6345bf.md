# DISPLAY 10.3 Class with a Member Function (part 2 of 2)

# Sample Dialogue

Enter today's date:
Enter month as a number: 10
Enter the day of the month: 15
Enter your birthday:
Enter month as a number: 2
Enter the day of the month: 21
Today's date is month = 10, day = 15
Your birthday is month = 2, day = 21
Happy Unbirthday!

# Calling member functions

Member functions for classes that you define are called in the same way as we described in Chapter 6 for predefined classes. For example, the program in Display 10.3 declares two objects of type DayOfYear in the following way:

```
DayOfYear today, birthday;
```

The member function output is called with the object today as follows:

```
today.output();
```

and the member function output is called with the object birthday as follows:

```
birthday.output();
```

# Encapsulation

Combining a number of items, such as variables and functions, into a single package, such as an object of some class, is called encapsulation.

# Defining member functions

When a member function is defined, the definition must include the class name because there may be two or more classes that have member functions with the same name. In Display 10.3 there is only one class definition, but in other situations you may have many class definitions, and each class may have a member function called output. The definition for the member function output of the class DayOfYear is shown in Display 10.3. The definition is similar to an ordinary function definition, but there are some differences.

The heading of the function definition for the member function output is as follows:

```
void DayOfYear::output()
```