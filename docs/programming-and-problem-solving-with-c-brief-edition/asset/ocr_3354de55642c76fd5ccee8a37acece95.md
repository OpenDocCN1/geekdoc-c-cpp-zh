If there is some reason that you want different internal representations for the enumerators, you can specify them explicitly like this:

```
enum Days {SUN = 4, MON = 18, TUE = 9, ... };
```

Nevertheless, there is rarely any reason to assign specific values to enumerators. With the Days type, we are interested in the days of the week, not in the way the machine stores this data internally. We do not discuss this feature any further, although you may occasionally see it in C++ programs.

Notice the style we use to capitalize enumerators. Because enumerators are, in essence, named constants, we capitalize the entire identifier. This is purely a style choice. Many C++ programmers use both uppercase and lowercase letters when they invent names for the enumerators.

Here is the syntax template for the declaration of an enumeration type. It is a simplified version, later in the chapter we expand it.

# Enum Declaration

```
enum Name { Enumerator, Enumerator ... };
```

Each enumerator has the following form:

# Enumerator

```
Identifier = ConstIntExpression
```

where the optional ConstIntExpression is an integer expression composed only of literal or named constants.

The identifiers used as enumerators must follow the rules for any C++ identifier. For example,

```
enum Vowel {'A', 'E', 'I', 'O', 'U'}; // Error
```

is not legal because the items are not identifiers. The declaration

```
enum Places {1st, 2nd, 3rd}; // Error
```

is not legal because identifiers cannot begin with digits. In the declarations

```
enum Starch {CORN, RICE, POTATO, BEAN};
```

```
enum Grain {WHEAT, CORN, RYE, BARLEY, SORGHUM}; // Error
```

type Starch and type Grain are legally individually, but together they are not. Identifiers in the same scope must be unique, so CORN cannot be defined twice.

Suppose you are writing a program for a veterinary clinic. The program must keep track of many different kinds of animals. The following enumeration type might be used for this purpose: