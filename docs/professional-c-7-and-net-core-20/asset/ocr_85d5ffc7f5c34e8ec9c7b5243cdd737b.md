this behavior with a Finnish sort, the following code creates a small sample console application in which some U.S. states are stored unsorted inside an array.

The method DisplayNames shown here is used to display all elements of an array or a collection on the console (code file SortingDemo/Program.cs):

```
public static void DisplayNames(string title, IEnumerable<string> names)
{
    Console.WriteLine(title);
    Console.WriteLine(string.Join("-", names));
    Console.WriteLine();
}
```

In the Main method, after creating the array with some of the U.S. states, the thread property CurrentCulture is set to the Finnish culture so that the following Array.Sort uses the Finnish sort order. Calling the method DisplayNames displays all the states on the console:

```
public static void Main()
{
    string[] names = { "Alabama", "Texas", "Washington", "Virginia",
        "Wisconsin", "Wyoming", "Kentucky", "Missouri", "Utah",
        "Hawaii", "Kansas", "Louisiana", "Alaska", "Arizona"};
    CultureInfo.CurrentCulture = new CultureInfo("fi-FI");
    Array.Sort(names);
    DisplayNames("Sorted using the Finnish culture", names);
    //...
}
```

After the first display of some U.S. states in the Finnish sort order, the array is sorted once again. If you want a sort that is independent of the users' culture, which would be useful when the sorted array is sent to a server or stored somewhere, you can use the invariant culture.

You can do this by passing a second argument to Array.Sort. The Sort method expects an object implementing IComparer with the second argument. The Comparer class from the System.Collections namespace implements IComparer. Comparer.DefaultInvariant returns a Comparer object that uses the invariant culture for comparing the array values for a culture-independent sort:

```
public static void Main()
{
    // ...
    // sort using the invariant culture
    Array.Sort(names, System.Collections.Comparer.DefaultInvariant);
    DisplayNames("Sorted using the invariant culture", names);
}
```

The program output shows different sort results with the Finnish and culture-independent cultures—Virginia is before Washington when using the invariant sort, and vice versa when using Finnish:

+   Sorted using the Finnish culture
+   Alabama-Alaska-Arizona-Hawaii-Kansas-Kentucky-Louisiana-Missouri-Texas-Utah-
+   Virginia-Washington-Wisconsin-Wyoming
+   Sorted using the invariant culture
+   Alabama-Alaska-Arizona-Hawaii-Kansas-Kentucky-Louisiana-Missouri-Texas-Utah-
+   Virginia-Washington-Wisconsin-Wyoming

> NOTE If sorting a collection should be independent of a culture, the collection must be sorted with the invariant culture. This can be particularly useful when sending the sort result to a server or storing it inside a file. To display a sorted collection to the user, it's best to sort it with the user's culture.