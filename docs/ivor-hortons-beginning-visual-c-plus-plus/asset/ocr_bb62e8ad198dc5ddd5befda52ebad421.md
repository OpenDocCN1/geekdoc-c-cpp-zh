The elements `Title`, `Author`, `Publisher`, and `Year` enclosed between the braces in the definition above may also be referred to as **members** or **fields** of the `BOOK` structure. Each object of type `BOOK` contains the members `Title`, `Author`, `Publisher`, and `Year`. You can now create variables of type `BOOK` in exactly the same way that you create variables of any other type:

```
BOOK Novel;    // Declare variable Novel of type BOOK
```

This declares a variable with the name `Novel` that you can now use to store information about a book. All you need now is to understand how you get data into the various members that make up a variable of type `BOOK`.

# Initializing a struct

The first way to get data into the members of a `struct` is to define initial values in the declaration. Suppose you wanted to initialize the variable `Novel` to contain the data for one of your favorite books, *Paneless Programming*, published in 1981 by the Gutter Press. This is a story of a guy performing heroic code development while living in an igloo, and, as you probably know, inspired the famous Hollywood box office success, *Gone with the Window*. It was written by I.C. Fingers, who is also the author of seminal three-volume work, *The Connisseur's Guide to The Paper Clip*. With this wealth of information, you can write the declaration for the variable `Novel` as:

```
BOOK Novel = {
    "Paneless Programming",    // Initial value for Title
    "I.C. Fingers",            // Initial value for Author
    "Gutter Press",            // Initial value for Publisher
    1981                       // Initial value for Year
};
```

The initializing values appear between braces, separated by commas, in much the same way that you defined initial values for members of an array. As with arrays, the sequence of initial values obviously needs to be the same as the sequence of the members in the struct in its definition. Each member of the structure `Novel` has the corresponding value assigned to it, as indicated in the comments.

# Accessing the Members of a struct

To access individual members of a `struct`, you can use the **member selection operator**, which is a period; this is sometimes referred to as the **member access operator**. To refer to a particular member, you write the `struct` variable name, followed by a period, followed by the name of the member that you want to access. To change the `Year` member of the `Novel` structure, you could write:

```
Novel.Year = 1988;
```

This would set the value of the `Year` member to 1988. You can use a member of a structure in exactly the same way as any other variable of the same type as the member. To increment the member `Year` by two, for example, you can write:

```
Novel.Year += 2;
```

This increments the value of the `Year` member of the `struct`, just like any other variable.