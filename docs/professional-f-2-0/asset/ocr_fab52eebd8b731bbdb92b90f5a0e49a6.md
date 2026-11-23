in every pixel in the equivalent of a 20MP image, my tests saw only a 10% performance improvement. Also, it's important to always keep in mind that value types are copied when passed unless they are inside an array or another reference type. This means that when you mutate them the changes will not show up in any parent function or method.

# SUMMARY

As you saw in this chapter, F# gives you the tools to mitigate many of the problems inherent in objected-oriented programming by providing a set of useful data constructs. Data immutability helps make your programs safe, parallelizable, and easy to understand.

However, F# neither enforces your use of immutable data structures nor good mutation practices. Without proper application F# code can be just as buggy, rigid, and difficult to maintain as any other language. This especially goes for the optimizations mentioned in the performance considerations section of this chapter. As the benefits only rarely outweigh the risks, it is best to always optimize only after your profiler has shown a problem. If you take only one thing away from this chapter, make it the careful consideration of all variables mutable.