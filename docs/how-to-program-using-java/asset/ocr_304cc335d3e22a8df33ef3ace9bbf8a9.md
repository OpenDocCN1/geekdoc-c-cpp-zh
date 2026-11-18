a personal thing and you will probably develop your own style for doing this as you gain more experience.

Our style is to use a single word letters or otherwise to combine two or three words and to capitalise the first letters of any words after the first (hence numDucks in the example). To save typing and to keep the program short and readable we abbreviate where the abbreviation is obvious, so number can become “num”, value becomes “val” and so on. That’s the convention we will use in the programs in the rest of this book. You’re free to copy it, to follow your own convention, or to follow some other system that you might be required to use. Whatever you do, think about the identifiers you choose and use a consistent system for choosing them.

# Declaring variables

Now it’s time for a more detailed look at variable declarations. The basic form of a declaration is:

```
<type> <identifier>;
```

The declaration specifies the type of the variable (the type of value that it can store) and states its identifier (its name). The line finishes with a semi-colon. If the variable is to be given an initial value the declaration can be extended:

```
<type> <identifier> = <initial value>;
```

Here are some examples with comments to explain them:

```
int grade; // an integer to hold a grade, no initial value
int grade=0; // an integer to hold a grade with initial value 0
char answer; // an answer to something - one character
String name="Gumboot"; // as above, with an initial value
boolean finished; // to hold “true” if finished
boolean finished = false; // as above, but with an initial value
```

If more than one variable of a particular type is to be declared in a program, they can both be named on the same line:

```
int aNumber, anotherNumber;
```

This version is used especially when the two variables have closely connected purposes. It is identical in meaning to two separate declarations:

```
int aNumber;
int anotherNumber;
```

The choice between the two is largely a matter of the programmer’s style and preference.

# Values and variables

Variables aren’t much use if a programmer can’t give them values. Variables are assigned values in an assignment statement. The general form of such a statement is:

```
<identifier> = <value>;
```

The left-hand side of the = sign is the name of the variable that we want to assign a value to and the right-hand side is the value. The effect is that the value of the variable whose identifier is on the left becomes equal to the value that is