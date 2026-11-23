```
return result;
}
return squareInternalMemory[x];
}
```

The function now uses a dictionary that maps parameters to results. A check is performed to see if the result value for the given input parameter is already in the dictionary, and if it can’t be found, it’s calculated. If the value is already in the dictionary, it is returned right away.

> It is often recommended to use the method Dictionary<K, V>. TryGetValue instead of the separate ContainsKey call and the indexer access in the previous code snippet. This is a valid recommendation given the performance characteristics of the dictionary implementation, which uses array storage internally. On the other hand, the Dictionary class follows design guidelines that promote naming independent from implementation details — in other words, when interfacing with a class called Dictionary, you shouldn’t think about how it works internally.
> 
> In examples in this book as well as in FCSLib, the approach of calling ContainsKey, followed by a separate indexer access, has been used occasionally for clarity. The code structure it enables is so much better than the combination of out parameter and TryGetValue call that the potential performance implications were disregarded. It goes without saying that you may have different priorities, or that your real-world implementation may require the use of TryGetValue or even an alternative to Dictionary as a whole.

This pattern is quite simple, but applying it internally is very repetitive. A field outside the function is needed for the dictionary, and if a class has a number of methods that use internal memoization, the resulting amount of code degrades readability and maintainability of the class. To improve that situation, FCSLib offers several classes that provide the common functionality around memoization. Because the pattern is still the same, the following example goes a long way in explaining the API:

```
static int SquareInternalAutoMemoized(int x) {
	var memory = Memoizer<int, int>.GetMemory("SquareInternalAutoMemoized");
	if ("memory".HasResultFor(x)) {
		int result = x * x;
		memory.Remember(x, result);
		return result;
	}
	return memory.ResultFor(x);
}
```

The class Memoizer<P, R> is the main entry point, which takes two generic parameters for the parameter and return type of the function. The GetMemory function requires a key, which must be unique in its scope — the function name is used in the sample code, although in circumstances where the class is used a lot, the full namespace, class, and function name might be smarter.