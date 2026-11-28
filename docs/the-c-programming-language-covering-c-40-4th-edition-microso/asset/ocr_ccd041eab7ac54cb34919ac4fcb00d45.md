An extension method $C_i.M_j$ is *eligible* if:

+   - $C_i$ is a nongeneric, non-nested class.
+   - The name of $M_j$ is *identifier*.
+   - $M_j$ is accessible and applicable when applied to the arguments as a static method as shown above.
+   - An implicit identity, reference, or boxing conversion exists from $expr$ to the type of the first parameter of $M_j$.

> > **ERIC LIPPERT** This rule ensures that making a method that extends `double` does not also extend `int`. It also ensures that no extension methods are defined on anonymous functions or method groups.

The search for C proceeds as follows:

+   - Starting with the closest enclosing namespace declaration, continuing with each enclosing namespace declaration, and ending with the containing compilation unit, successive attempts are made to find a candidate set of extension methods:
+     - If the given namespace or compilation unit directly contains nongeneric type declarations $C_i$ with eligible extension methods $M_j$, then the set of those extension methods is the candidate set.
+     - If namespaces imported by using namespace directives in the given namespace or compilation unit directly contain nongeneric type declarations $C_i$ with eligible extension methods $M_j$, then the set of those extension methods is the candidate set.
+   - If no candidate set is found in any enclosing namespace declaration or compilation unit, a compile-time error occurs.
+   - Otherwise, overload resolution is applied to the candidate set as described in (§7.5.3). If no single best method is found, a compile-time error occurs.
+   - C is the type within which the best method is declared as an extension method.

Using C as a target, the method call is then processed as a static method invocation (§7.5.4).

> > **BILL WAGNER** This processing is somewhat complicated, and it reinforces the recommendation that you should not create duplicate extension methods in different namespaces.