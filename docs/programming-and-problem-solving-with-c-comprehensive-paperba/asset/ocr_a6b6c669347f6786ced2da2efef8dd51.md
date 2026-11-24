As you can see, the FunctionTemplate is very similar to the ClassTemplate, with two exceptions: the TemplateParamList can be omitted under some special circumstances¹ and the template parameter specification is followed by a FunctionDefinition rather than a ClassDefinition.

For example, we code the Insert function as the following function template:

```
template<class ItemType>
void GList<ItemType>::Insert(ItemType item)
{
    data[length] = item;
    length++;
}
```

Notice how we must write GList with <ItemType> appended to it so that the compiler knows to which specialization of GList we are referring. Multiple specializations within a class are also possible (though no examples are provided here), and the compiler needs to be told which one is which in every case.

If the client declares a type GList<float>, the compiler generates a function definition similar to the following:

```
void GList<float>::Insert(float item)
{
    data[length] = item;
    length++;
}
```

# Another Way of Implementing Incoming Parameters: const References

Thus far we have used a very simple rule for implementing parameters in our functions: Incoming parameters are passed by value, and all other parameters are passed by reference. This rule is necessary because value parameters are copies of their arguments, meaning that those arguments are protected from being changed by the function. In this way, we avoid certain kinds of side-effect errors. Reference parameters allow the function to directly access the argument, which is necessary whenever a value must be passed back through a parameter.

For parameters of built-in types and simple, small objects, the copying that takes place for a value parameter is comparable in efficiency to the passing of an address that occurs with a reference parameter. When we use objects that are larger in size, however, copying them consumes much more time. Templates make it simple to generate large and complex data structures—for example, we can instantiate either a list of large objects or a list of ints from the same implementation. As a result, we can create a template that is efficient for simple types, yet horribly slow for complex types. Even when the operations performed by the template on the complex types are fast, the cost of copying to value parameters dominates the processing time.

1. Once a template function is defined, an additional definition, called an explicit specialization, can be written that redefines the function for a specific type. This redefinition is preceded by template<>, and the heading of the function includes the type to appear in angle brackets following the function name. There is controversy in the C++ community about the use of explicit specializations, and their definition may change in a future version of the language. Thus we do not discuss them further here. Even so, you should be aware of the implications of seeing template followed by empty brackets, in case you encounter such code elsewhere.