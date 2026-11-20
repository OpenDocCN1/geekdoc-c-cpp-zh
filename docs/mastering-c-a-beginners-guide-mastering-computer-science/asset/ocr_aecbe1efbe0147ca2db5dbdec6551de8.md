+   - Method signature honesty.

This concept means that method signature of pure functions is thoughtfully. Often in nonfunctional codes, we will encounter methods with no return value or parameter that does something. By viewing the signature, we don't know what the input and output of this function are and what it does. Also, the name of the methods is not an authentic source of information in this regard. So the only choice we have is to read the entire function.

But in pure functions, we immediately receive a lot of information about what a function does just by looking at its signature. Sometimes that is all we need to know about a function, and that's far more clear and faster than the nonpure functions.

Functional programming is a kind of programming paradigm in C# that is always combined with object-oriented programming. C# allows you to use imperative programming using object-oriented concepts, but it also uses declarative programming. In declarative programming, you are using a more descriptive way to define what you need to do and not how you need to do some action, as we discussed earlier. For example, imagine that you want to find the top 10 books with a price less than 20 ordered by title. In functional programming, you can able to define something like:

```
books.Where[price<20].OrderBy(title).
Take(10);
```