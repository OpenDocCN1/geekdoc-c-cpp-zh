following section.

# Using cin.ignore

To solve this problem, the cin.ignore function can be used. This function tells the cin object to skip characters in the keyboard buffer. Here is its general form:

```
cin.ignore(n, 'c');
```

The arguments shown in the parentheses are optional. If they are used, n is an integer and c is a character. They tell cin to skip n number of characters, or until the character c is encountered. For example, the following statement causes cin to skip the next 20 characters or until a newline is encountered, whichever comes first:

For example, the following statement causes cin to skip the next 20 characters or until a newline is encountered, whichever comes first:

```
cin.ignore(20, '\n');
```

If no arguments are used, cin will only skip the very next character. Here's an example:

```
cin.ignore();
```

The statements that mix cin >> and cin.get can be repaired by inserting a cin.ignore statement after the cin >> statement:

```
cout << "Enter a number: ";
cin >> number;    // Skip the newline
cin.ignore();
cout << "Enter a character: ";
cin >> ch;
cout << "Thank you!" << endl;
```

# Useful String Functions and Operators

The C++ string class provides a number of functions, called member functions, for working with strings. One that is particularly useful is the length function, which tells you how many characters there are in a string. Here is an