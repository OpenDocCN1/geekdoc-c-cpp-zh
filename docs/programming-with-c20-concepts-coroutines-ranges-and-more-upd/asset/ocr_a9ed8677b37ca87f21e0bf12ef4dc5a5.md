![](bbox=[0.14, 0.09, 0.88, 0.26])

Figure 1.1: The different places where we can constrain a template or template argument.

# Table 1.1: When to use which constraint form

| | Type | When to use |
|---|---|---|
| C1 | type-constraint | Use this when you already know that a template type parameter has a certain constraint. For example, not all types are allowed. In Figure 1.1 the type is limited to a floating-point type. |
| C2 | requires-clause | Use this when you need to add constraints for multiple template type or non-type template parameters. |
| C5 | trailing requires-clause | Use this for a method in a class template to constrain it based on the class template parameters. |

# 1.4 The requires-expression: The runway for Concepts

We've already seen the two forms of a requires-clause. It is time to look at our Add example again and see what we can improve with the help of Concepts.

The current implementation of Add only prevents mixed types. Let's call this requirement A of Add. By that, the implementation leaves a lot unspecified:

+   - B Add can nonsensically be called with only one parameter. The function's name, on the other hand, implies that things are added together. It would make more sense if Add would also require to be called with at least two parameters. Everything else is a performance waste.

+   - C The type used in Args must support the + operation. This is a very subtle requirement that harshly yells at us once we violate it. It is also a design choice of