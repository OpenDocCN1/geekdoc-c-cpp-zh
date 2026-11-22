# 14: generics

The strong type checking provided by Object Pascal is useful for improving the correctness of the code, a topic I’ve stressed a lot in this book. Strong type checking, though, can also be a nuisance, as you might want to write a procedure or a class that can act on different data types. This issue is addressed by a feature of the Object Pascal language, also available in similar languages like C# and Java, called generics.

The concept of generic or template classes comes from the C++ language. This is what I wrote in 1994 in a book about C++:

> You can declare a class without specifying the type of one or more data members: this operation can be delayed until an object of that class is actually declared. Similarly, you can define a function without specifying the type of one or more of its parameters until the function is called.

**note** The book this text is extracted from is “Borland C++ 4.0 Object-Oriented Programming”, written by me with Steve Tendon in the early 90ies.

This chapter delves into the topic, starting with the foundations but also covering some advanced usage scenarios, and even indicating how generics can even be applied to standard visual programming.