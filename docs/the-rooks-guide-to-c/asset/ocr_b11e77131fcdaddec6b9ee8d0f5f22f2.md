Alternatively, a space can be added like so:

```
    string v1 = "Hello", v2 = "World";
    cout << v1 + " " + v2 << endl;
    //
    // Outputs:
    // Hello World
```

The first two concatenates the two strings to create one string that contains "Hello World", and the third concatenates three strings to produce the same result.

When reading strings from std::cin, the default behavior is to collect all characters until the first whitespace (a tab, space, or newline) character that it finds in the input. For example, if the user inputs "Hello World" in the following code, std::cin stops reading at the first whitespace, and thus the string would contain only "Hello". If we want to read the entire line of text, we need to use the getline() function, which reads until the first newline character. This is how you use the getline() function:

```
    string myString;
    getline(cin, myString);
```

This function call will take the entire line of input, including all whitespace characters, and store it in the variable myString.

We can also find out the length of the string by using the member function length() with any string object. For example, if we wanted to find the length of a string entered by a user and store it in a variable named stringLength, we might do this:

```
    string myString;
    int stringLength;
    getline(cin, myString);
    stringLength = myString.length();
    cout << "The string you entered was "
         << stringLength
         << " characters long."
         << endl;
```

Aside from finding the length of a string, we can search for certain characters in the string by using the find() and rfind() member functions. For example, if we wanted to find a single space in a string variable named myString that contains "Hello World", we would do this:

```
    string myString = "Hello World";
    int spot = myString.find(" ");
```