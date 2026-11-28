# Figure 3-6

![](bbox=[0.37, 0.125, 0.69, 0.245])

When the `cin >>` statement in line 4 reads the data the user entered, it stops when it comes to the newline character. The newline character is not read, but remains in the keyboard buffer. Input statements that read data from the keyboard only wait for the user to enter a value if the keyboard buffer is empty, but now it's not empty. When the `cin.get` function in line 6 executes, it begins reading the keyboard buffer from where the previous input operation stopped, and it finds the newline character. So it uses it and does not wait for the user to input another value. You can remedy this situation by using the `cin.ignore` function, described in the following section.

# Using cin.ignore

The `cin.ignore` function tells the `cin` object to skip one or more characters in the keyboard buffer. Here is its general form:

```
cin.ignore(n, c);
```

The arguments shown in the parentheses are optional. If they are used, n is an integer and c is a character. They tell `cin` to skip n number of characters, or until the character c is encountered. For example, the following statement causes `cin` to skip the next 20 characters or until a newline is encountered, whichever comes first:

```
cin.ignore(20, '\n');
```

If no arguments are used, cin will only skip the very next character. Here's an example:

```
cin.ignore();
```

The problem that previously occurred when `cin >>` and `cin.get` statements were intermixed can be avoided by inserting a `cin.ignore` statement after the `cin >>` statement, as shown below. This causes the newline character left behind by `cin >>` to be bypassed, forcing `cin.get` to wait for the user to enter another character.

```
cout << "Enter a number: ";
cin >> number;
cin.ignore(); // Skip the newline character
cout << "Enter a character: ";
cin.get(ch);
cout << "Thank You!" << endl;
```

# Useful string Member Functions and Operators

C++ string objects also have a number of member functions. For example, if you want to know the length of the string that is stored in a string object, you can call the object's `length` member function. Here is an example of how to use it.

```
string state = "New Jersey";
int size = state.length();
```