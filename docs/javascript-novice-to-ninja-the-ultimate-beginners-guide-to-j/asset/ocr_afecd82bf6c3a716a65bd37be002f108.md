```
name.length; // retrieve the name variable's length property
<< 5
```

As you can see, this tells us that there are five characters in the string stored in the name constant.

# Good Habits

You may have noted that we're using the const keyword to declare the variable above. We also finished each line with a semicolon. Strictly speaking, this isn't really required for these short examples, but it's good practice and we'll be doing it in all the examples in the book. I would encourage you to do the same so you get yourself into a good habit. Believe me, it will be useful by the time we are writing larger, more complex applications later in the book.

An alternative notation you can use to access a primitive data type's properties are square brackets:

```
name['length']; // note the property name is in quote marks
<< 5
```

It's usually more common to use the dot notation due to it requiring less typing, although there are some occasions, which we'll come across later in the book, when the square bracket notation is preferable.

All properties of primitive data types are immutable, meaning they're unable to be changed. You can try, but your efforts will be futile:

```
name.length;
<< 5
name.length = 7; // try to change the length
<< 7
name.length; // check to see if it's changed
```