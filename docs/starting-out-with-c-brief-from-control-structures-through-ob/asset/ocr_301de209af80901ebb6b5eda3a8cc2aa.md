# Program 14-10 (continued)

```
// Store the distance in first.
first.setFeet(feet);
first.setInches(inches);

// Get another distance.
cout << "Enter another distance in feet and inches: ";
cin >> feet >> inches;

// Store the distance in second.
second.setFeet(feet);
second.setInches(inches);

// Compare the two objects.
if (first == second)
    cout << "first is equal to second.\n";
if (first > second)
    cout << "first is greater than second.\n";
if (first < second)
    cout << "first is less than second.\n";

return 0;
}
```

+   **Program Output with Example Input Shown in Bold**
+   Enter a distance in feet and inches: **6.5 [Enter]**
+   Enter another distance in feet and inches: **3 10 [Enter]**
+   first is greater than second.
+   
+   **Program Output with Different Example Input Shown in Bold**
+   Enter a distance in feet and inches: **5 5 [Enter]**
+   Enter another distance in feet and inches: **5 5 [Enter]**
+   first is equal to second.
+   
+   **Program Output with Different Example Input Shown in Bold**
+   Enter a distance in feet and inches: **3 4 [Enter]**
+   Enter another distance in feet and inches: **3 7 [Enter]**
+   first is less than second.

# Overloading the << and >> Operators

Overloading the math and relational operators gives you the ability to write those types of expressions with class objects just as naturally as with integers, floats, and other built-in data types. If an object's primary data members are private, however, you still have to make explicit member function calls to send their values to cout. For example, assume distance is a FeetInches object. The following statements display its internal values:

```
cout << distance.getFeet() << " feet, ";
cout << distance.getInches() << " inches";
```

It is also necessary to explicitly call member functions to set a FeetInches object's data. For instance, the following statements set the distance object to user-specified values: