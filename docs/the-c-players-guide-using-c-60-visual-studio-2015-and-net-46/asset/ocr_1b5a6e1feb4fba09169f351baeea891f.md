# The ‘internal’ Access Modifier

There is one other type of access modifier that we should probably discuss at this point. That is the **internal** access modifier. If something is marked as **internal**, this means that it can be used anywhere inside the current project or **assembly**. While there are some exceptions to this, you can generally think of an assembly as a single project in compiled form, resulting in a single EXE or DLL.

Things that are public are available to anyone who has access to the assembly, even if it is lives in a different assembly or project. If you intend for something to be used widely, it should be public.

But **public** is very... accessible. Anyone who has the compiled code can do things with it. In some cases, you’re building your types for your own personal use, but your intention isn’t to give it all out to anyone who has your program. Sometimes, public feels like **oversharing**.

And this isn’t just about being greedy and selfish, either. Anything that is a part of your public interface—anything that you present to the outside world with the **public** keyword—is something that you are going to have to maintain and support. Any changes you make to them will directly affect the people using them. It is good advice to limit the things you want to make public to as few things as possible.

This is where the **internal** access modifier comes into play. The **internal** modifier means that it can be used by anything in the same project or assembly, but anything outside of the assembly does not have access to it.

The reason I bring this all up here and now is because we have already seen and used the internal accessibility level without realizing it. I indicated before that instance variables or methods that don’t have an explicitly stated accessibility level default to **private**. Well classes default to **internal**.

If the top of your class says:

```
class Book // Or any other name...
{
```

This means the class has the **internal** accessibility level. If you want to be able to use the class outside of the original project, you’ll need to change that to:

```
public class Book
{
```

Alternatively, you can also explicitly state that a class is internal, or that a method or instance variable is internal by using the **internal** keyword:

```
internal class AnyClass
{
    internal int aNumber;
    internal void DoSomething()
    {
    }
}
```

I should mention that if your class is internal, but a method or instance variable is public, that people outside of the assembly still won’t be able to get access to it. The type itself must be public first, in order to even check if the member is publicly available.