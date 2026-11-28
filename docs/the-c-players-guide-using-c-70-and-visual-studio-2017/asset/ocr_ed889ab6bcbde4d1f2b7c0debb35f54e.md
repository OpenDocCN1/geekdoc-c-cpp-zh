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

We'll get different results for each of these methods, because a default implementation of the method but the GoogleSearch and RbsSearchEngine 'alter the deal' and override the original implementation, swapping it out for their own. The CLR is smart enough to know which method to use at the right time.

This type of setup, where calling the same method signature results in different methods actually being executed, is the crux of polymorphism. Polymorphism means 'many forms,' and in this situation, we can see that calling the same method results in different behaviors or forms.

# Revisiting the 'base' Keyword

Last chapter, when we looked at creating constructors in a derived class, we saw the base keyword, which lets us access the constructors from the base class. We can also use the base keyword elsewhere to access non-private things from the base class, including its methods and properties.

While most of the time, you can directly access things in the base class without actually needing to use the base keyword, when you override a method, you'll be able to use the base keyword to still get access to the original implementation of the method.

This is convenient for the cases in which you want to override a method by doing everything the old method did, and then a little more. For example:

```
public override string[] Search(string findThis)
{
    // calls the version in the base class.
    string[] originalResults = base.Search(findThis);

    if(originalResults.Length == 0)
        Console.WriteLine("There are no results.");
```