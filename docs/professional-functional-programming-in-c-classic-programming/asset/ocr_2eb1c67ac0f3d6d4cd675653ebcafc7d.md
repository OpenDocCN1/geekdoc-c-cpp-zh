The Reduce step itself is really just about the parameters given to the Functional.Foldl function, in this case summing up of all values. Each per-group result is then wrapped in a tuple together with the key value from the group, and the list of these tuples is the result of the overall operation. In the sample, a final block of code is used to output the word counting results for the piece of Hamlet:

```
foreach (var t in results)
    Console.WriteLine("{0}: {1}", t.Item1, t.Item2);
```

Now that the steps are all in place, the whole process can be abstracted out into a helper function:

```
static IEnumerable<Tuple<TKey, TReduceResult>>
    MapReduce<TKey, TValue, TReduceInput, TReduceResult>(
    Converter<TValue, IEnumerable<Tuple<TKey, TReduceInput>>> mapStep,
    Func<TReduceResult, Tuple<TKey, TReduceInput>, TReduceResult> reduceStep,
    TReduceResult reduceStartVal,
    IEnumerable<TValue> list)
{
    var mapReduceResults = new List<Tuple<TKey, TReduceInput>>();
    mapStep.Each(item => mapReduceResults.AddRange(item));
    var groups = mapReduceResults.Group(pair => pair.Item1, pairs);
    return Functional.Map(
        g => Tuple.Create(g.Key,
        Functional.Foldl(reduceStep, reduceStartVal, g.Values)), groups);
}
```

The functionality stays the same — don't be confused by the various generic type variables; you should easily recognize the steps described earlier. Type inference does a good job in this case, and the entire word counting operation now boils down to this:

```
var newResults =
    MapReduce(
    text =>
    word => Tuple.Create(word, 1),
    text.Split(new[] { ' ', Environment.NewLine },
    StringSplitOptions.RemoveEmptyEntries)),
    (r, v) => r + v.Item2,
    new[] { hamlet });
```

In spite of a certain usefulness, the function MapReduce has not been made a part of FCSlib. There is value in the pattern of MapReduce alone, but it has been hinted before that a certain infrastructure is necessary to be able to apply it easily to any given problem, and to benefit from parallelization as well. It wouldn't be too hard to make a few more steps in that direction, but a complete engine with all the necessary data pipelining is outside the scope of this book.

# ABSTRACTING THE PROBLEM

Having a MapReduce engine available doesn't solve any problems automatically. An important step is to abstract any given problem in such a way that it fits the pattern. Another consideration is of making the executable code for a given problem available to the engine together with the data — but