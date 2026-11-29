
Each thread picks up one record from the database, and processes the partial result locally in the thread. When a thread finishes its job (that is, there are no more records to process), it merges the partial result into the aggregated one.

### LISTING 10-9: Parallel Query Implemented Manually

```csharp
private IEnumerable<LiResult> ManualParallelQuery(string wordToSearch)
{
    var result = new Dictionary<int, LiResult>();
    int partitionsCount = Environment.ProcessorCount;
    int remainingCount = partitionsCount;
    IEnumerator<LiRecord> enumerator = LiRecords.GetEnumerator();
    // --- Resource protection block for enumerator
    try
    {
        // --- Synchronization of partitions
        using (var done = new ManualResetEvent(false))
        {
            // --- Each partition has its own thread
            for (int i = 0; i < partitionsCount; i++)
            {
                ThreadPool.QueueUserWorkItem(obj =>
                {
                    var partialResult = new Dictionary<int, LiResult>();
                    while (true)
                    {
                        LiRecord record;
                        // --- Lock (inefficient) to access the next element
                        lock (enumerator)
                        {
                            if (!(enumerator.MoveNext())) break;
                            record = enumerator.Current;
                        }
                        if (String.Compare(record.Word, wordToSearch, true) == 0)
                        {
                            LiResult book;
                            // --- Lock (inefficient) to aggregate result
                            lock (partialResult)
                            {
                                if (partialResult.TryGetValue(record.Book, out book))
                                    book.WordCount++;
                                else
                                    partialResult.Add(record.Book,
                                        new LiResult(record.Book, 1));
                            }
                        }
                    }
                    // --- Merge partial result to the aggregated result
                    lock (result)
                    {
                        foreach (var item in partialResult.Values)
                        {
                            LiResult book;
                            if (result.TryGetValue(item.Book, out book))
                                book.WordCount += item.WordCount;
                            else
                                result.Add(item.Book, item);
                        }
                        // --- Sign that job is ready when last partition finished
                        if (Interlocked.Decrement(ref remainingCount) == 0) done.Set();
                    }
                });
            }
            // --- Wait for partitions to finish their job
            done.WaitOne();
        }
    }
    finally
    {
        enumerator.Dispose();
    }
    return result.Values;
}
```

Code file [MainWindow.xaml.cs] available for download at Wrox.com

The first thing you notice is that this code is really complex, and, despite the comments, understanding it is not really easy. Only a little part of this code deals with the real calculation logic. All other parts are required to synchronize threads, and coordinate resource access.

With PLINQ, this coding nightmare is as simple as the LINQ implementation. Listing 10-10 shows the code, which removes all the pain points from the manual parallel query implementation.

### LISTING 10-10: Query Definition with PLINQ

```csharp
private IEnumerable<LIResult> UsingParallelLinq(string wordToSearch)
{
    return from record in LIRecords.AsParallel()
           where String.Compare(record.Word, wordToSearch, true) == 0
           group record by record.Book into book
           select new LIResult(book.Key, book.Count());
}
```

Code file [MainWindow.xaml.cs] available for download at Wrox.com

This query definition is almost the same as the PLINQ solution in Listing 10-8. The only difference is the AsParallel() method that tells operations on LIRecords can be executed using multiple CPU cores. This simple extension causes the Parallel LINQ provider to plan the execution so that the whole query is divided into independent chunks capable of running concurrently, and merges the partial results together forming the final result. Behind the scenes, PLINQ has many strategies to execute the query. Sometimes it requires more than one pass to produce the results.

## Comparing LoremIpsumQuery Implementations

Table 10-1 shows a comparison of the four approaches used in LoremIpsumQuery. The table contains the execution times and the performance ratio (in percentages) related to the imperative query in Listing 10-7.

### TABLE 10-1: Query Implementations

| IMPLEMENTATION TYPE | EXECUTION TIME (IN MS) | PERFORMANCE |
|---|---|---|
| Imperative query | 7.386 | 100 percent |
| Query declaration with LINQ | 7.580 | 97 percent |
| Imperative multi-thread query | 12.985 | 57 percent |
| Query declaration with PLINQ | 2.171 | 340 percent |

This table indicates that LINQ produces almost the same result (3 percent slower) as that of the manual imperative query implementation. Results also show that the manual multithread strategy used in Listing 10-9 was counterproductive. Instead of accelerating the query, the inefficient locking solution made it slower than the original one.

The last row of the table clearly shows that PLINQ really did a great job. The machine it was running on had four CPU cores, and a real 340 percent performance. PLINQ has a definitely better strategy that was used in Listing 10-9!

## Influencing PLINQ Behavior

The AsParallel() method transforming a sequential query into a parallel one retrieves a ParallelQuery<TSource> object, where TSource represents the type of object on which to execute the query. ParallelQuery<TSource> defines standard query operators as extension methods, and so the compiler uses them to replace the where, select, group by, orderby, and other clauses with those methods (with full accordance of the C# language specification of query expressions).

There are a few extension methods having a With prefix that can be used to influence how a parallel query is executed. Table 10-2 describes these methods.

### TABLE 10-2: Extension Methods Influencing PLINQ Behavior

| METHOD | DESCRIPTION |
| --- | --- |
| WithDegreeOfParallelism | Sets the degree of parallelism to use in a query. Degree of parallelism is the maximum number of concurrently executing tasks that will be used to process the query. The method accepts one integer parameter that sets this degree. As of this writing, it is not documented how the query works when this value is greater than the number of CPU cores. |
| WithExecutionMode | Sets the execution mode of the query. The method accepts a ParallelExecutionMode enumeration parameter that has two values with the following meaning: Default — By default, the system will use algorithms for queries that are ripe for parallelism, and will avoid algorithms with high overheads that will likely result in slowdowns for parallel execution. ForceParallelism — Parallelizes the entire query, even if that means using high-overhead algorithms. PLINQ is designed to exploit opportunities for parallelism. However, not all queries benefit from parallel execution. For example, when a query contains a single user delegate that does very little work, the query will usually run faster sequentially. This is because the overhead involved in enabling parallelizing execution is more expensive than the speedup that is obtained. |
| WithMergeOptions | Sets the merge options for this query, which specify how the query will buffer output. The method accepts a ParallelMergeOptions enumeration parameter that has the following four values: Default — Use the default merge type, which is AutoBuffered. NotBuffered — This option causes each processed element to be returned from each thread as soon as it is produced. This behavior is analogous to “streaming” the output. If the AsOrdered() operator (described later) is present in the query, NotBuffered preserves the order of the source elements. Although NotBuffered starts yielding results as soon as they are available, the total time to produce all the results might still be longer than using one of the other merge options. AutoBuffered — This option causes the query to collect elements into a buffer, and then periodically yield the buffer contents all at once to the consuming thread. This is analogous to yielding the source data in “chunks,” instead of using the “streaming” behavior of NotBuffered. AutoBuffered may take longer than NotBuffered to make the first element available on the consuming thread. |
