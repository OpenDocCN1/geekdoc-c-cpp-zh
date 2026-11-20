A module can also provide an implementation but does need to export it. If we do not want our function to be visible to the main program, we will omit the export specifier in the module. This makes the implementation private to the module:

```
export module mymodule;
export int myfunction() { return 123; }
int myprivatefunction() { return 456; }
```

If we have a module with a namespace in it, and a declaration inside that namespace is exported, the entire namespace is exported. Within that namespace, only the exported functions are visible Example:

```
mymodule2.cpp:
export module mymodule2;
namespace MyModule
{
    export int myfunction() { return 123; }
}
```

```
main2.cpp:
import mymodule2;
int main()
{
    int x = MyModule::myfunction();
}
```

# 40.4.2 Concepts

Remember the class templates and function templates providing generic types T? If we want our template argument T to satisfy certain requirements, then we use concepts. In other words, we want our T to satisfy certain compile-time criteria. The signature for a concept is: