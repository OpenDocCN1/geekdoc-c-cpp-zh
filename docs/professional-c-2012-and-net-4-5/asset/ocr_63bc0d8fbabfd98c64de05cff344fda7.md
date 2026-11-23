In the following example here, a lambda expression of type `Func<int, int>` requires one `int` parameter and returns an `int`. The parameter for the lambda expression is defined with the variable `x`. The implementation also accesses the variable `someVal`, which is outside the lambda expression. As long as you do not assume that the lambda expression creates a new method that is used later when `f` is invoked, this might not look confusing at all. Looking at this code block, the returned value calling `f` should be the value from `x` plus `5`, but this might not be the case:

```
int someVal = 5;
Func<int, int> f = x => x + someVal;
```

Assuming the variable `someVal` is later changed, and then the lambda expression invoked, the new value of `someVal` is used. The result here invoking `f(3)` is 10:

```
someVal = 7;
Console.WriteLine(f(3));
```

In particular, when the lambda expression is invoked by a separate thread, you might not know when the invocation happened and thus what value the outside variable currently has.

Now you might wonder how it is possible that at all to access variables outside of the lambda expression from within the lambda expression. To understand this, consider what the compiler does when you define a lambda expression. With the lambda expression `x => x + someVal`, the compiler creates an anonymous class that has a constructor to pass the outer variable. The constructor depends on how many variables you access from the outside. With this simple example, the constructor accepts an `int`. The anonymous class contains an anonymous method that has the implementation as defined by the lambda expression, with the parameters and return type:

```
public class AnonymousClass
{
    private int someVal;

    public AnonymousClass(int someVal)
    {
        this.someVal = someVal;
    }

    public int AnonymousMethod(int x)
    {
        return x + someVal;
    }
}
```

Using the lambda expression and invoking the method creates an instance of the anonymous class and passes the value of the variable from the time when the call is made.

# Closures with Foreach Statements

foreach statements have an important change with C# 5 in regard to closures. In the following example, first a list named values is filled with the values 10, 20, and 30. The `Funcs` variable references a generic list in which each object references a delegate of type `Func<int>`. The elements of the `funcs` list are added within the first `foreach` statement. The function added to the list is defined with a lambda expression. This lambda expression makes use of the variable `val` that is declared outside of the lambda as a loop variable with the `foreach` statement. The second `foreach` statement iterates through the list of `funcs` to invoke every method that is referenced:

```
var values = new List<int>() { 10, 20, 30 };
var funcs = new List<Func<int>>();

foreach (var val in values)
```