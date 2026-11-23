```
{
   count int arraySize = 5000000;
   var r = new Random();
   return Enumerable.Range(0, arraySize).Select(x => r.Next(140)).ToList();
}
```

Now you can use a LINQ query to filter the data, do some calculations, and get an average of the filtered data. The query defines a filter with the where clause to summarize only the items with values < 20, and then the aggregation function sum is invoked. The only difference to the LINQ queries you’ve seen so far is the call to the AsParallel method:

```
static void LinqQuery(IEnumerable<int> data)
{
   var res = (from x in data.AsParallel()
   where Math.Log(x) < 4
   select x).Average();
   //...
}
```

Like the LINQ queries shown already, the compiler changes the syntax to invoke the methods AsParallel, Where, Select, and Average. AsParallel is defined with the ParallelEnumerable class to extend the IEnumerable<T> interface, so it can be called with a simple array. AsParallel returns ParallelQuery<TSource>. Because of the returned type, the Where method chosen by the compiler is ParallelEnumerable.Where, instead of Enumerable.Where. In the following code, the Select and Average methods are from ParallelEnumerable as well. In contrast to the implementation of the IEnumerable class, with the ParallelEnumerable class the query is partitioned so that multiple threads can work on the query. The collection can be split into multiple parts whereby different threads work on each part to filter the remaining items. After the partitioned work is completed, merging must occur to get the summary result of all parts:

```
static void ExtensionMethods(IEnumerable<int> data)
{
   var res = data.AsParallel()
   .Where(x => Math.Log(x) < 4)
   .Select(x => x).Average();
   //...
}
```

When you run this code, you can also start the task manager, so you can confirm that all CPUs of your system are busy. If you remove the AsParallel method, multiple CPUs might not be used. Of course, if you don’t have multiple CPUs on your system, then don’t expect to see an improvement with the parallel version.

# # Partitioners

The AsParallel method is an extension not only to the IEnumerable<T> interface, but also to the Partitioner class. With this you can influence the partitions to be created.

The Partitioner class is defined within the namespaces System.Collections.Concurrent and has different variants. The Create method accepts arrays or objects implementing IList<T>. Depending on that, as well as on the parameter loadBalance, which is of type Boolean and available with some overloads of the method, a different partitioner type is returned. For arrays, the classes DynamicPartitionerForArray<T>Source> and StaticPartitionerForArray<T>Source>, are used. Both of which derive from the abstract base class OrderablePartitioner<T>Source>.

In the following example, the code from the “Parallel Queries” section is changed to manually create a partitioner instead of relying on the default one (code file ParallelLinqSample/Program.cs):

```
static void UseAPartitioner(IList<int> data)
{
```