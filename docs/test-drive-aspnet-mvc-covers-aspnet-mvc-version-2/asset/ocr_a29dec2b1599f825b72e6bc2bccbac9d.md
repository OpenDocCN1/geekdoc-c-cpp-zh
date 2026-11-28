![](bbox=[0.136, 0.068, 0.778, 0.172])

Figure 2.4: A success message indicates that all the tests are passing. On a color screen you'll see a green bar.

# Getting the Test to Pass

Now we're going to switch over to the _functional code_ to make this test pass:

```
Download Todd/Welcomer.cs

public class Welcomer
{
    public static string SayHello()
    {
        return "Hello World";
    }
}
```

Hurray, the test passes (Figure 2.4)! We had to change the string that SayHello() returns to be Hello World. We could refactor our code now to see whether we can clean it up or reduce duplication, but it’s looking good the way it is. Now we can start the whole cycle again and write another test for our next requirement.

TDD is more than just a way of testing your code. It is a way to drive your design through small incremental steps. Some developers say that TDD stands for “test-driven design,” because writing tests first strongly influences your application architecture to be more loosely coupled and modular. This approach to design produces more flexibility and easier-to-understand code.

Mastering TDD takes plenty of practice, and in this book you’ll get a lot of it. However, if you would like to learn even more about TDD, I highly recommend Kent Beck’s book _Test-Driven Development: By Example_ [Bec02]. Although the book uses Java and Python to work through examples, the principles apply to C# and ASP.NET MVC.