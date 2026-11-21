This code simply outputs the contents of the bc object in this order:

Twas, brillig, and, the, slithy, toves

If you want to provide alternative iteration mechanisms presenting the data in a different sequence, you can implement additional properties that implement the IEnumerable interface and that use an iterator for returning data. For example, the Reverse property of the BasicCollection<T> class, shown here, emits the data in the list in reverse order:

```
public IEnumerable<T> Reverse
{
    get
    {
        for (int i = data.Count - 1; i >= 0; i--)
            yield return data[i];
    }
}
```

You can invoke this property as follows:

```
BasicCollection<string> bc = new BasicCollection<string>();
bc.FillList("Twas", "brillig", "and", "the", "slithy", "toves");
foreach (string word in bc.Reverse)
    Console.WriteLine(word);
```

This code outputs the contents of the bc object in reverse order:

toves, slithy, the, and, brillig, Twas

# Defining an Enumerator for the Tree<TItem> Class by Using an Iterator

In the next exercise, you will implement the enumerator for the Tree<TItem> class by using an iterator. Unlike the preceding set of exercises, which required the data in the tree to be preprocessed into a queue by the MoveNext method, you can define an iterator that traverses the tree by using the more natural recursive mechanism, similar to the WalkTree method discussed in Chapter 18.

# Add an enumerator to the Tree<TItem> class

+   1. Using Visual Studio 2010, open the BinaryTree solution located in the \Microsoft Press\ Visual CSharp Step By Step\Chapter 19\Iterator\BinaryTree folder in your Documents folder. This solution contains another copy of the BinaryTree project you created in Chapter 18.