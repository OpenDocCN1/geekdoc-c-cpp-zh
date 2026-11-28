```
void getNumber(int &number)
{
    cout << "Enter an integer between 1 and 100: ";
    cin >> number;
    while (number < 1 || number > 100)
    {
        cout << "This value is out of the allowed range.\n"
        << "Enter an integer between 1 and 100: ";
    }
}
```

39.
A) The data type of value2 and value3 must be declared.
The function is declared void but returns a value.
B) The assignment statement should read:
average = (value1 + value2 + value3) / 3.0;
The function is declared as a double but returns no value.
C) width should have a default argument value.
The function is declared void but returns a value.
D) The parameter should be declared as:
int &value
The cin statement should read:
cin >> value;
E) The functions must have different parameter lists.

# Chapter 7

+   1. Abstract Data Type
+   3. procedural and object-oriented
+   5. data and procedures (i.e., functions)
+   7. instantiating
+   9. member variables
+   11. encapsulation
+   13. member variables, member functions
+   15. mutator
+   17. class
+   19. return
+   21. destroyed
+   23. default
+   25. constructor, destructor
+   27. public
+   29. False. It can be both passed to a function and returned from a function.