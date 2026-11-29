In spite of all of those downsides, we were able to add a tested feature. I don't like to do this refactoring, but I will use it if my back is against the wall. Often it is a good predecessor to Sprout Class (63). To see this, imagine wrapping SequenceClassGapfor in a class called GapFinder.

> Primitivize Parameter (385) leaves code in a rather poor state. Overall, it is better to add the new code to the original class or to use Sprout Class (63) to build up to some new abstractions that can serve as a base for further work. The only time I use Primitivize Parameter is when I feel confident that I will take the time to bring the class under test later. At that point, the function can be folded into the class as a real method.

# Steps

To Primitivize Parameter, follow these steps:

+   1. Develop a free function that does the work you would need to do on the class. In the process, develop an intermediate representation that you can use to do the work.
+   
+   2. Add a function to the class that builds up the representation and delegates it to the new function.