# Name Lookup

+   Since C++ name lookup rules are quite complicated, we only present a simplified (and therefore not fully correct) description of them here.

+   Qualified lookup. If the name `A` is preceded by the scope-resolution operator, as in `::A` or `X::A`, then use qualified name lookup.
+   
+   - In the first case, look in the global namespace for `A`. In the second case, look up `X`, and then look inside it for `A`.
+   - If `X` is a class and `A` is not a direct member, look in all of the direct bases of `X` (and then each of their bases). If `A` is found in more than one base, fail.

+   Argument-dependent lookup. Otherwise, if the name is used as a function call, such as `A(X)`, use argument-dependent lookup.
+   
+   - Look for `A` in the namespace in which the type of `X` was declared, in the friends of `X`, and if `X` is a template instantiation, similarly for each of the arguments involved.

+   Unqualified lookup. Start with unqualified lookup if argument-dependent lookup does not apply.
+   
+   - Start at the current scope and work outwards until the name is found.