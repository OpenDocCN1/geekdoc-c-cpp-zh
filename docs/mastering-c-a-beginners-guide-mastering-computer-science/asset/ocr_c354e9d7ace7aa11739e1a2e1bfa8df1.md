# Reference Type Constraints

Basically, you can constrain a type argument to be a reference type. You just put the keyword class instead of a type name. If you are using C# 8.0, and are in an enabled nullable annotation context, the meaning of this annotation changes: It requires the type argument to be a non-nullable reference type. In case you also specify the class, the type argument can either be nullable or a non-nullable reference type. Standard syntax:

```
public class Bar<T>
    where T : class
...
```

This constraint prevents using value types such as int, double, or any struct as the type argument. Its presence enables your code to do three things that would not otherwise be possible. First, it means that you can add code that tests whether variables of the relevant type are null. Second, you can use it as the operator’s target type. This is just a variation on the first feature—the as keyword requires a reference type because it can produce a null result.

The third feature that a reference type constraint allow is the capacity to use certain other generic types. It’s often useful for generic code to apply one of its types arguments as an argument for another generic type. If that other type specifies a constraint, you’ll need to put the same constraint on your type parameter. So if some other type specifies a class constraint, this might need you to constrain one of your arguments in the same way.

Of course, this does raise the question of why the type you’re using needs the constraint in the first place. The reason