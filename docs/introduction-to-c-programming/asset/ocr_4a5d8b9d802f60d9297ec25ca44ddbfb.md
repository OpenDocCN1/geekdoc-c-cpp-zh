# Declaration of C Variables

As we mentioned in an earlier page, Variables represent values in a program that can change their values while a program is running.

C syntax requires that all Variables must be defined before they are used in the program. You define a variable by associating a data type with the variable, using the following syntax:

# C Variable Declaration Syntax:

```
type identifier;
type identifier1, identifier2;
type identifier = value;
```

type is one of the five base C data types we already discussed:

```
int float double char string
```

identifier is a name chosen by you to identify the variable you would like to declare for your use in your program. The syntax of variables is limited to the rules previously outlined for C identifiers.

In a single declaration statement, you're allowed to declare as many variables of the same type as you would like. This is done by creating a list of variables by simply separating each variable name with a comma.

You can also initialize (immediately assign a value) to a variable in the declaration statement by following the identifier name with an equal sign and then the value you would like to assign it.

As is true of all commands in C, the declaration of C variables ends with a semicolon.

# Examples of C variable declaration:

```
int x;

string FirstName;

float percentage;

int total, sum, value;
```