are looking for a specific sequence of values, while you do not care where exactly in the collection this sequence resides, you can use a double-dot character to represent a range of any values. And, of course, you can combine all of these to perform more sophisticated pattern matching.

# Sequence pattern matching demonstrated

To demonstrate how sequence pattern matching works, we will create a **PatternMatching** folder inside our project. Then, we will add a **Collection Operations.cs** file to it and populate it with the following content:

```
namespace NewFeatures.PatternMatching;

public class CollectionOperations
{
    private List<int> items = new List<int>
    {
        2, 3, 6, 7, 8
    };

    public bool MatchExactSequence => items is [2, 3, 6, 7, 8];

    public bool MatchWithDiscard => items is [2, _, _, _, 8];

    public bool MatchWithRange => items is [2, ..];
}
```

In this class, we have the following three fields:

+   1. **MatchExactSequence** performs an exact match. This means that the collection the sequence is being compared against must be comprised of exactly the same sequence as the one specified.
+   
+   2. **MatchWithDiscard** method only cares that the collection has a specific number of items and that items at the index of 0, 2, and 4 have specific values. It does not care what values the items at the indexes of 1 and 3 have.
+   
+   3. **MatchWithRange** method only cares that the first item of the collection is 2. It does not care how many more items there are in the collection and what they are.

But the good news is that this new pattern matching feature does not only work with classic collection types but also with fairly recently added char span types. And this is what we will have a look at next.