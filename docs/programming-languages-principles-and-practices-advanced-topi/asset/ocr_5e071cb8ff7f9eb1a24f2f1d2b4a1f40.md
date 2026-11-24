![](bbox=[0.35, 0.12, 0.65, 0.3])

Could the type checker have come to any other conclusion about the types of the five nodes in this tree? No, not even if the declarations of a and i were missing. Here's how it would do it. First the type checker would assign type variables to all the names for which it did not already have types. Thus, if a and i do not yet have types, we need to assign some type variable names to them. Since these are internal names that should not be confused with program identifiers, let us use a typical convention and assign the Greek letters α and β as the type variables for a and i. See Figure 8.12.

![](bbox=[0.35, 0.45, 0.65, 0.58])

Note in particular that both occurrences of i have the same type variable β. Now the type checker visits the subscript node, and infers that, for this to be correct, the type of a must actually be an array (in fact, array of γ, where γ is another type variable, since we don't yet have any information about the component type of a). Also, the type checker infers that the type of i must be int (we assume that the language only allows int subscripts in this example). Thus, β is replaced by int in the entire tree, and the situation looks like Figure 8.13.

![](bbox=[0.35, 0.73, 0.65, 0.86])