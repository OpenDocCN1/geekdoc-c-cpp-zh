When you define `CBox` as a class, you are essentially defining a new data type, similar to when you defined the `Box` structure. The only differences here are the use of the keyword `class` instead of `struct`, and the use of the keyword `public` followed by a colon that precedes the definition of the members of the class. The variables that you define as part of the class are called **data members** of the class, because they are variables that store data.

You have also called the class `CBox` instead of `Box`. You could have called the class `Box`, but the MFC adopts the convention of using the prefix `c` for all class names, so you might as well get used to it. MFC also prefixes data members of classes with `m_` to distinguish them from other variables, so I’ll use this convention, too. Remember, though, that in other contexts where you might use C++ and in C++/CLI in particular, this will not be the case; in some instances, the convention for naming classes and their members may be different, and in others, there may be no particular convention adopted for naming entities.

The `public` keyword is a clue to the difference between a structure and a class. It just specifies that the members of the class that follow the keyword are generally accessible, in the same way as the members of a structure are. By default, the members of a class are not generally accessible and are said to be **private**, and to make members accessible, you must precede their definitions with the keyword `public`. The members of a `struct`, on the other hand, are public by default. The reason that class members are private by default is because, in general, an object of a class should be a self-contained entity such that the data that make the object what it is should be **encapsulated** and only changed under controlled circumstances. As you’ll see a little later in the chapter, though, it’s also possible to place other restrictions on the accessibility of members of a class.

You can declare a variable, `bigBox`, say, which represents an instance of the `CBox` class type like this:

```
CBox bigBox;
```

This is exactly the same as declaring a variable for a `struct`, or, indeed, for any other variable type. After you have defined the class `CBox`, declarations for variables of this type are quite standard.

# First Class

The notion of class was invented by an Englishman to keep the general population happy. It derives from the theory that people who knew their place and function in society would be much more secure and comfortable in life than those who did not. The famous Dane, Bjarne Stroustrup, who invented C++, undoubtably acquired a deep knowledge of class concepts while at Cambridge University in England and appropriated the idea very successfully for use in his new language.

Class in C++ is similar to the English concept, in that each class usually has a very precise role and a permitted set of actions. However, it differs from the English idea because class in C++ has largely socialist overtones, concentrating on the importance of working classes. Indeed, in some ways, it is the reverse of the English ideal, because, as you will see, working classes in C++ often live on the backs of classes that do nothing at all.

# Operations on Classes

In C++, you can create new data types as classes to represent whatever kinds of objects you like. As you’ll come to see, classes (and structures) aren’t limited to just holding data; you can also define