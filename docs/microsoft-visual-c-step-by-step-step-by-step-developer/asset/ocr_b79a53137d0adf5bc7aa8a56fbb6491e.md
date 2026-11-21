2. In Solution Explorer, double-click Program.cs in the PLINQ project to display the file in the Code and Text Editor window.

This is a console application. The skeleton structure of the application has been created for you. The Program class contains methods named Test1 and Test2 that illustrate a pair of common scenarios. The Main method calls each of these test methods in turn.

Both test methods have the same general structure: They create a LINQ query (you will add the code to do this later in this set of exercises), run it, and display the time taken. The code for each of these methods is almost completely separate from the statements that actually create and run the queries.

3. Add the following using directive to the list at the top of the file:

```
using System.Linq;
```

The operators used by LINQ are implemented as extension methods in this namespace.

4. Examine the Test1 method. This method creates a large array of integers and populates it with a set of random numbers between 0 and 200. The random number generator is seeded, so you should get the same results every time you run the application.

5. Immediately after the first // TO DO: comment in this method, add the LINQ query shown here in bold:

```
// TO DO: Create a LINQ query that retrieves all numbers greater than 100
var over100 = from n in numbers
where TestIfTrue(n > 100)
select n;
```

This LINQ query retrieves all the items in the numbers array that have a value greater than 100. The test n > 100 is not by itself computationally intensive enough to show the benefits of parallelizing this query, so the code calls a method named TestIfTrue, which slows it down a little by performing a SpinWait operation. The SpinWait method causes the processor to continuously execute a loop of special “no operation” instructions for a short period, keeping the processor busy but not actually doing any work. (This is known as spinning.) The TestIfTrue method looks like this:

```
public static bool TestIfTrue(bool expr)
{
    Thread.SpinWait(100);
    return expr;
}
```

6. After the second // TO DO: comment in the Test1 method, add the following code shown in bold:

```
// TO DO: Run the LINQ query, and save the results in a List<int> object
List<int> numbersOver100 = new List<int>(over100);
```

Remember that LINQ queries use deferred execution, so they don’t run until you retrieve the results from them. This statement creates a List<int> object and populates it with the results of running the over100 query.