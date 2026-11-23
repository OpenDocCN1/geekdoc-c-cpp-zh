```
```csharp
Tuple.Create(0m, 0m), // Starting value
sequence); // Source sequence
var avg = resultTuple.Item2 / resultTuple.Item1;
```
```

By applying the first two arguments to Foldl, a function is created that takes a sequence at its one remaining parameter and returns a Tuple with both the sum of the values and the number of the values. This function can then be composed with a second function that takes a Tuple as a parameter and returns the result of dividing Item2 by Item1. Here's the complete function:

```
```csharp
var avgCalculator = Functional.Compose(Functional.Apply(
Functional.FoldDelegate<decimal, Tuple<decimal, decimal>>(
(r, v) => Tuple.Create(r.Item1 + v, r.Item2 + v), Tuple.Create(0m, 0m)),
t => t.Item2 / t.Item1));
```
```

avgCalculator is now a function that takes a sequence of decimal values and returns the average of these values.

Using all of these helper functions, plus Functional.Take, you can chain together a test call to calculate the average of the top n SalesVolumes from a sequence of Customers. Here's what it looks like:

```
```csharp
var avg = avgCalculator(Functional.Take(3, orderer(
salesVolumeExtractor(GetCustomers()))));
```
```

In the example line, the value n is fixed to 3 and the sequence of customers, which is supposed to become a parameter, is deeply nested in the call. This is the outstanding task: shape the nested construct into a function that can easily be called and reused itself. A call to the resulting function should look like this:

```
```csharp
var avg = salesVolumeAverage(GetCustomers(), 3);
```
```

Simple composition takes care of the ordering step after the SalesVolumes have been extracted:

```
```csharp
var getOrderedSalesVolumes = Functional.Compose(salesVolumeExtractor, orderer);
```
```

getOrderedSalesVolumes is now a function that takes a sequence of Customer objects and returns a sequence of SalesVolumes, sorted in descending order.

The restriction of the sequence to n values is the next step, which Functional.Take can perform. Unfortunately, the parameters on this function are in the wrong order, so that it can't be composed with getOrderedSalesVolumes. Using a curried version of that function, the function Functional.Swap can turn around the order of the parameters, so it suits the purpose better.

```
```csharp
var take = Functional.Swap(Functional.Curry(Functional.TakeDelegate<decimal>())); 
```
```

At this point, take is a function that takes a sequence and returns a function that takes an int n, which returns a sequence with (at most) the first n elements of the original sequence. The preceding sentence does indeed make sense; it is written like that to represent the fact that take is a curried function. Its first parameter is a sequence, so it is now possible to compose getOrderedSalesVolumes, which returns a sequence, with take, which accepts a sequence.