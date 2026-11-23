MySpace Qizmt is an open source system that implements MapReduce, which can be readily installed on your own machine or machines. Qizmt is reasonably well documented in a wiki and getting started with your own C#-written MapReduce “jobs” is straightforward. Unfortunately the project status is a little unclear: At the time of writing, the latest public download (which is called an alpha version) is from February 2010.

Numerous other products, some of them commercial, exist in the .NET space that make MapReduce an option for C# developers. Depending on your needs, it makes sense to consider implementing the pattern yourself. In the case where your needs don’t involve any infrastructure outside of the machine where the code executes, MapReduce still offers a simple and widely accepted pattern for the implementation of parallel data algorithms.

Curiously, Google doesn’t provide access to a MapReduce service similar to the Amazon offering. In the cloud computing space, Google has its own offering called App Engine. There are independent projects that implement MapReduce for this platform, but nothing official from Google. It has also become known that Google has moved on from MapReduce for the indexing needs of its Web search engine. MapReduce is not a golden bullet, and Google’s decision is purely requirements based. For extensible, parallelizable, infrastructure-backed systems that perform data and compute intensive tasks, MapReduce can be a great solution.

# NUNIT

You’re probably familiar with the unit-testing framework NUnit, the .NET variant of the original Java-based JUnit. Just in case you don’t do unit testing at all (and you should, of course!), here’s how NUnit can be used to implement a test:

```
```
public static class Calculator {
    public static int Add (int a, int b) {
        return a + b;
    }
}
...
[TestFixture]
public class Tests {
    [Test]
    internal void AddTest1 () {
        Assert.AreEqual (20 + 10, Calculator.Add(20, 10));
    }
}
```
```

Using a test runner, a program that loads the assembly with the tests inside and executes all the methods marked with the attributes, you can now execute the tests against your implemented functionality. When a test fails, the Assert.AreEqual() method (or one of the other methods in the Assert class) throws an exception, and the test runner outputs information about the test that has failed and the exception it has caught.