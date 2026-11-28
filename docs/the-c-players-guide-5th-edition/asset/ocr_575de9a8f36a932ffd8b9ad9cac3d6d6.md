# ITERATORS AND THE YIELD KEYWORD

The concept of IEnumerable<T> and IEnumerator<T> is straightforward: present items one at a time until you reach the end of the data. Most of the time, when IEnumerable<T> pops up, it is because you are using some existing collection type, such as arrays, List<T>, or Dictionary<T>. Iterators are another way to create an IEnumerable<T>. While you could implement the IEnumerable<T> interface (it is small), many C# programmers find iterators easier. An iterator is a special method that will produce or “yield” values one at a time. Here, the word “yield” means “to produce or provide,” as you might see in an agricultural context. The following is an iterator method, which produces an IEnumerable<T> of the numbers 1 through 10:

```
IEnumerable<int> SingleDigits()
{
    for (int number = 1; number <= 10; number++)
        yield return number;
}
```

This returns an IEnumerable<int>, which you can use in a foreach loop:

```
foreach (int number in SingleDigits())
    Console.WriteLine(number);
```

Iterator methods are evaluated lazily. It does not produce the entire collection of items instantly. Only enough code in SingleDigits will run to encounter the next yield return statement as items are requested. When the foreach loop needs the first item, this method will run just enough code to reach the yield return statement. The next time a number is needed, execution within the method will resume where it left off and go until yield return is reached a second time. This repeats until all ten numbers have been produced and the SingleDigits method ends, or the foreach loop quits asking for more numbers.

You can have any logic in an iterator, including multiple yield return statements.

A yield break; statement will cause the sequence to end without getting to the method’s closing curly brace.

Iterators do not have to ever complete. You can generate a sequence of items indefinitely. For example, this code will generate the sequence -1, +1, -1, +1, ... forever:

```
IEnumerable<int> AlternatingPattern()
{
    while (true)
    {
        yield return -1;
        yield return +1;
    }
}
```

There will always be more items to generate, no matter how far you go. And notably, this doesn’t take up any memory because the items are produced on demand.

On the other hand, trouble is lurking if you attempt to materialize the entire IEnumerable<int> into a list or expect a foreach loop to find the end. This runs out of memory:

```
List<int> numbers = AlternatingPattern().ToList();
```

And this code will never terminate: