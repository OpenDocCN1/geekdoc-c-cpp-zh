```
Console.WriteLine(current);
```

The line that says `void CountToTen()`, the curly braces, and everything inside them defines a new `CountToTen` method.

For the moment, let’s focus on that `void CountToTen()` line. This line *declares* or creates a method and establishes how to use it.

`CountToTen` is the method’s name. Like variables, you have a lot of flexibility in naming your methods, but most C# programmers will use `UpperCamelCase` for all method names.

The `void` part, before the name, is the method’s *return type*. We’ll deal with this in more depth later. For now, all we need to know is that `void` means the method does not produce a result.

Every method declaration includes a set of parentheses containing information for the method to use. `CountToTen` doesn’t need any information to do its job, so we’ve left the parentheses empty for now.

After the declaration is the method’s *body*, containing all the code that should run when called. In this case, the body is the curly braces and all statements in between. All of the code we have used in the past—loops, *ifs*, calls to `Console.WriteLine`, etc.—can all be used in any method you create.

# Local Functions

Our definition of `CountToTen` above puts it inside of the main method. The code map below illustrates this arrangement:

![](bbox=[0.39, 0.53, 0.61, 0.74])

Until now, we have only seen methods that live directly in a class. For example, `WriteLine` lives in `Console`, and `Main` lives in `Program`. This code map shows that methods can also be defined inside other methods.

Once we start making classes (Level 18), nearly all of our methods will live in a class. Until then, we can define methods inside our main method.

While we’re on the subject, let’s get precise in our terminology: C# programmers often use the words *method* and *function* synonymously. But there are some subtle differences. Formally, any reusable, callable code block is a function. A function is also a method if it is a member of a class. So technically, `Main` is a method, but `CountToTen` is not. Functions that are defined inside of other functions are known as *local functions*. So `CountToTen` is a local function, but