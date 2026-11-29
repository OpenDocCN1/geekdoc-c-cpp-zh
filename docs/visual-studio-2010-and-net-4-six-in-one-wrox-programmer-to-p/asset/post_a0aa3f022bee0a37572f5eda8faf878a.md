
const byte ToSearch = 123;
byte[][] DumpInfo = new byte[BytesSeries][];

Parallel.For(0, BytesSeries, index =>
{
    var blob = new byte[BlobSize];
    new Random((int)DateTime.Now.Ticks).NextBytes(blob);
    lock (DumpInfo) { DumpInfo[index] = blob; }
});

Parallel.For(0, BytesSeries, (index, state) =>
{
    if (state.ShouldExitCurrentIteration) return;

    Console.WriteLine("Search in blob #{0}", index);
    foreach (byte b in DumpInfo[index])
    {
        if (b == ToSearch)
        {
            Console.WriteLine("Halt request in #{0}", index);
            state.Stop();
            break;
        }
    }
});

Console.WriteLine("Press Enter to exit...");
Console.ReadLine();
}

Code file (Program.cs) available for download at Wrox.com

The DumpInfo two-dimensional array holds 100,000 blobs, each of them having a size of 100 bytes. The first Parallel.For loop initializes the blobs with random bytes, and this loop does not use ParallelLoopState. The second Parallel.For loop iterates through blobs and searches for a byte with a value of 123. In the iteration body, state represents the ParallelLoopState instance. When 123 is found, the Stop method signs the loop is about to be halted. Because, at the entry the iteration body the ShouldExitCurrentIteration property is checked, any iteration bodies starting after Stop will immediately return without searching the blob. Figure 10-15 shows an output of this example.

![](img/82380937858cf194794c233587bd3c1e_476_0.png)

FIGURE 10-15: Output of the Parallel.For example

A consequence of iterations running concurrently is that the Stop request may occur in many iteration bodies, in even more than the maximum degree of parallelism! This output was generated on a quad-core machine, and shows that five iterations invoked Stop while the whole loop halted.

In the example, you could use IsStopped instead of ShouldExitCurrentIteration without changing the behavior.

## Parallel.For<TLocal>()

The Parallel.For<TLocal>() method allows the loop to pass data (an instance of TLocal type) among the iteration bodies. The method has the following overloads:

```
ParallelLoopResult For<TLocal>(int fromInclusive, int toExclusive,
Func<TLocal> localInit, Func<int, ParallelLoopState, TLocal, TLocal> body,
Action<TLocal> localFinally);

ParallelLoopResult For<TLocal>(long fromInclusive, long toExclusive,
Func<TLocal> localInit, Func<long, ParallelLoopState, TLocal, TLocal> body,
Action<TLocal> localFinally);

ParallelLoopResult For<TLocal>(int fromInclusive, int toExclusive,
ParallelOptions options, Func<TLocal> localInit,
Func<int, ParallelLoopState, TLocal, TLocal> body, Action<TLocal> localFinally);

ParallelLoopResult For<TLocal>(long fromInclusive, long toExclusive,
ParallelOptions options, Func<TLocal> localInit,
Func<long, ParallelLoopState, TLocal, TLocal> body, Action<TLocal> localFinally);
```

The semantics of fromInclusive, toExclusive and options are exactly the same as in the case of For. However, the iteration body handling is extended with a thread-local state-variable instance. You must pass three delegates (localInit, body, and localFinally) to the methods with the following meaning:

- localInit — This delegate represents a function retrieving an instance of TLocal. This is called exactly once for each thread, before any iterations would run on that thread. You must use this method to set up the initial value of the TLocal instance.
- body — This delegate does the iteration. In addition to the iteration index and the ParallelLoopState instance, it accepts the TLocal instance of the thread running the current iteration. Your iteration should do its work, and retrieve a TLocal instance to be passed to the next iteration that will run on the same thread.
- localFinally — This delegate is called exactly once for each thread, passing the last state of the thread's TLocal state-variable. This is the best place to consolidate thread-level results into an accumulated loop result. Of course, this delegate is called after all iterations running on the current thread are completed.

An example tells the story much more clearly. Let's modify the algorithm in Listing 10-12 so that all occurrences of the byte value searched are counted and the blob with the lowest index containing that value is also recorded. Listing 10-13 shows the modified code.

## LISTING 10-13: Program.cs Demonstrating Parallel.For<TLocal>

```csharp
using System;
using System.Threading.Tasks;

namespace ParallelForTLocal
{
    class Program
    {
        static void Main(string[] args)
        {
            const int BytesSeries = 100000;
            const int BlobSize = 100;
            const byte ToSearch = 123;
            byte[][] DumpInfo = new byte[BytesSeries][];

            Parallel.For(0, BytesSeries, index =>
            {
                var blob = new byte[BlobSize];
                new Random((int)DateTime.Now.Ticks).NextBytes(blob);
                lock (DumpInfo) { DumpInfo[index] = blob; }
            });

            var result = new SearchInfo { FirstBlobNo = BytesSeries };

            Parallel.For<SearchInfo>(0, BytesSeries,
            // --- Thread-level initializer
            // => new SearchInfo { FirstBlobNo = BytesSeries },
            // --- Iteration body
            (index, state, searchInfo) =>
            {
                var counter = 0;
                foreach (byte b in DumpInfo[index])
                if (b == ToSearch) counter++;
                if (counter > 0)
                {
                searchInfo.Count += counter;
                if (searchInfo.FirstBlobNo > index)
                searchInfo.FirstBlobNo = index;
                }
                return searchInfo;
            },

            // --- Thread-level finalizer
            (searchInfo) =>
            {
                lock (result)
                {
                result.Count += searchInfo.Count;
                if (searchInfo.FirstBlobNo < result.FirstBlobNo)
                {
                result.FirstBlobNo = searchInfo.FirstBlobNo;
                }
                }
            });
            Console.WriteLine("Value {0} found {1} times, first in DumpInfo[{2}]",
                ToSearch, result.Count, result.FirstBlobNo);
            Console.WriteLine("Press Enter to exit...");
            Console.ReadLine();
        }
    }

    class SearchInfo
    {
        public int FirstBlobNo { get; set; }
        public int Count { get; set; }
    }
}
```

Code file [Program.cs] available for download at Wrox.com

In the code, SearchInfo represents the TLocal instance passed to the iteration bodies. The Parallel.For<SearchInfo> call takes three delegates implemented as lambda functions (each is marked with a comment). The first delegate initializes this SearchInfo instance. The second delegate is the iteration body. When the byte value searched is found in the current blob, the SearchInfo instance is modified accordingly. Notice that this delegate returns the modified (if there were any modifications) version of this instance; and it will be passed to the next iteration on the same thread.

When a thread finishes, the thread-level SearchInfo instance's Count property shows the number of byte value matches, while FirstBlobNo is the lowest instance index that has a matching byte — and these property values are for the iterations running on that thread.

The third delegate is about consolidating the thread local results into the accumulated result, which is displayed at the end.

> The Parallel.For<SearchInfo>() could be used without the <SearchInfo> generic parameter, because the C# compiler could infer the type from the delegates passed as arguments. However, it is a good practice to indicate it, especially when you are using lambda functions for delegates, because it helps reading and understanding.

## Parallel.ForEach

The Parallel.ForEach method is very similar to the Parallel.For method. It allows executing iteration bodies concurrently. The ForEach method also resembles For, because it has two main branches. ForEach<TSource> provides the functionality similar to For, while ForEach<TSource, TLocal> implements the construct allowing communication among iteration bodies.

However, there is an essential difference between For and ForEach. While For iterates through a range of integral values (int or long), ForEach iterates through elements of an IEnumerable<TSource>. The ForEach method has more overloads than For — actually, each variant of For has the matching variant of ForEach. Consider the following method signatures of For:

```
ParallelLoopResult For(int fromInclusive, int toExclusive, ParallelOptions options, Action<int, ParallelLoopState> body);
```

```
ParallelLoopResult For<TLocal>(int fromInclusive, int toExclusive, ParallelOptions options, Func<TLocal> localInit, Func<int, ParallelLoopState, TLocal, TLocal> body, Action<TLocal> localFinally);
```

You can find the matching versions of ForEach overloads as shown in the following code snippet:

```
ParallelLoopResult ForEach<TSource>(IEnumerable<TSource> source, ParallelOptions parallelOptions, Action<TSource, ParallelLoopState> body)
```

```
ParallelLoopResult ForEach<TSource, TLocal>(IEnumerable<TSource> source, ParallelOptions parallelOptions, Func<TLocal> localInit, Func<TSource, ParallelLoopState, TLocal, TLocal> body, Action<TLocal> localFinally)
```

The semantics for how the ParallelLoopState value, the localInit, body, and localFinally delegates are used is exactly the same as introduced earlier when treating the For methods. A slight difference is that the body delegate takes an instance of TSource instead of an iteration index. There are method overloads where you can pass both a TSource instance and a long index to the body delegate with the following signature:

```
Func<TSource, ParallelLoopState, long, TLocal, TLocal> body
```

When you think about how to implement a parallel For or ForEach cycle, you'll recognize that the work should somehow be partitioned, so that it may be distributed among the CPU cores (or threads). It's very easy to partition a range of integers as represented by the fromInclusive and toExclusive parameters. However, partitioning an IEnumerable<T> is more difficult, because its length is unknown, and it can be traversed only sequentially.

The TPL uses an abstraction represented by the Partitioner<T> for partitioning strategies of IEnumerable<T> collections. In several scenarios, when the data in the collection is orderable (for example, items in a Dictionary can be ordered by item keys), partitioning should be done with ordering. The OrderingPartitioner<T> class is an abstraction for this.

ForEach has overloads where the source parameter of the methods can be represented by a Partitioner<T> or OrderedPartitioner<T>, instead of IEnumerable<T>.
