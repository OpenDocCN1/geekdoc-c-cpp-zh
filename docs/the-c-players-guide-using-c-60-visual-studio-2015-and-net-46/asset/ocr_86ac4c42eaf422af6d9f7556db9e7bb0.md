To change the implementation for the derived class, we simply create a new copy of the method, along with our new custom-made implementation, and add in the override keyword.

If the base class didn't use the virtual keyword for a method you want to override, you're not going to be able to override it. The virtual keyword is the base class's way of saying, "I give you permission to do something different with this method," while the override keyword is the derived class's way of saying "You gave me permission, so I'm going to use it and take things in a different direction."

You don't need to override virtual methods, you're just allowed to. And if a class has more than one virtual method, you can override some and not others.

Naturally, you can make any number of derived classes that do things their own way:

```
class RbsSearchEngine : SearchEngine
{
    public override string[] Search(string findThis)
    {
        return new string[] {
            "I found something.", // Thanks EDI
            "I found this for you." // Thanks SIRI
        };
    }
}
```

Here's where it gets interesting. Because our derived classes RbsSearchEngine and GoogleSearch are inherited from the SearchEngine class, we can use them anywhere a SearchEngine object is required:

```
SearchEngine searchEngine1 = new SearchEngine(); // The plain old original one.
SearchEngine searchEngine2 = new GoogleSearch();
SearchEngine searchEngine3 = new RbsSearchEngine();
```

But now we can use that Search method, and depending on the actual type, the various implementations will be called:

```
string[] defaultResults = searchEngine1.Search("hello");
string[] googleResults = searchEngine2.Search("hello");
string[] rbsResults = searchEngine3.Search("hello");
```

We'll get different results for each of these methods, because each of these three types define the method differently. The default SearchEngine class provides a default implementation of the method but the GoogleSearch and RbsSearchEngine "alter the deal" and override the original implementation, swapping it out for their own. The CLR is smart enough to know which method to use at the right time.

This type of setup, where calling the same method signature results in different methods actually being executed, is the crux of polymorphism. Polymorphism means "many forms," and in this situation, we can see that calling the same method results in different behaviors or forms.

# Revisiting the 'base' Keyword

Last chapter, when we brought up creating constructors in a derived class, we brought up the base keyword, which lets you access the constructors from the base class. We can also use the base keyword elsewhere to access non-private things from the base class, including its methods and properties.