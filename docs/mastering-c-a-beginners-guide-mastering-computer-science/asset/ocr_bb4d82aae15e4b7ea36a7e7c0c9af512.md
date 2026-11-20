```
}
class Test
{
    static void Main(string[] args)
    {
        Derived d = new Derived();
    }
}
```

In this example, we have made a subclass and passed int during delivering it. class delivered: generic<int>.

# GENERIC TYPES AND METHODS

Generic types and methods are visually distinguishing because they always have angle brackets (< and >) after the name. These include a comma-separated list of arguments or parameters. The same argument/parameter distinction applies here as with methods: The declaration specifies a list of parameters. When you decide to apply the method or type, you deliver arguments for those parameters. So List<T> defines a single type parameter, T, and List<int> supplies a type argument, int, for that parameter.

Type parameters can be named any way you like, within the usual constraints for identifiers in C#. There's a usual but not universal convention of using T when there's only one parameter. For multiparameter generics, you tend to see somewhat more descriptive names.

# Generic Types

Classes, interfaces, and structs can all be generic. The syntax for structs and interfaces is similar: The type name is