Second, the template parameter takes the place of an explicit type name within the code. So what do we pass to this parameter? A data type name. This may seem strange at first, because when we pass arguments to functions, we always pass variable names or expressions, not data names. Furthermore, passing an argument to a template has an effect at compile time—the compiler generates a new class definition from the template. In contrast, passing an argument to a function has an effect at run time.

# Instantiating a Class Template

Given the GList class template, the client program can use code like the following to create several lists whose components are of different data types:

```
// Client code
GList<int> list1;
GList<float> list2;
GList<string> list3;

list1.Insert(356);
list2.Insert(84.375);
list3.Insert("Muffler bolt");
```

In the declarations of list1, list2, and list3, the data type name enclosed in angle brackets is the template argument. When the compiler encounters the declarations of list1, list2, and list3, it generates (instantiates) three distinct class types and gives its own internal name to each of the three types. You might imagine that the declarations are transformed internally into something like this:

```
GList_int list1;
GList_float list2;
GList_string list3;
```

In C++ terminology, the three new class types are called template classes or generated classes (as opposed to the class template from which they were created). Individually, each concrete class that is generated from a template is known as a specialization of the template.

When the compiler instantiates a template, it literally substitutes the template argument for the template parameter throughout the class template. For example, the first time the compiler encounters GList<int> in the client code, it generates a new class by substituting int for every occurrence of ItemType in the class