Our Rename function can now simply call this helper method to create the modified person:

```
public static Person Rename(Person person, string firstName)
{
    return person.With(firstName: firstName);
}
```

The advantages might not be obvious with only two properties, but no matter how many properties the type consists of, this syntax allows us to only list the properties we want to modify as named arguments.

Making functions pure requires even more discipline than making objects immutable. There are no language features available to help the programmer ensure that a particular function is pure. It is your own responsibility to not use any kind of internal or external state, to not cause side effects and to not call any other functions that are not pure.

Of course, there is also nothing stopping you from only using the function arguments and calling other pure functions, thus making the function pure. The Rename function above is an example of a pure function: it does not call any non-pure functions or use any data other than the arguments passed to it.

Multiple functions can be composed into one by defining a new function, which calls all the composed functions in its body (let us ignore the fact that there is no need to ever call Rename multiple times in a row):

```
public static Person MultiRename(Person person)
{
    return Rename(Rename(person, "Jane"), "Jack");
}
```

The signature of the Rename function forces us to nest the calls, which can become difficult to read and comprehend as the number of function calls increases. If we use the With method instead, our intent becomes clearer:

```
public static Person MultiRename(Person person)
{
    return person.With(firstName: "Jane").With(firstName: "Jack");
}
```