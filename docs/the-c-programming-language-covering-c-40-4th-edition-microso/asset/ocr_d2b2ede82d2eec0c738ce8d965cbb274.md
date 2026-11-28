# 7.5.2.7 Explicit Parameter Type Inferences

An explicit parameter type inference is made from an expression E to a type T in the following way:

+   If E is an explicitly typed anonymous function with parameter types U1...Uk and T is a delegate type or expression tree type with parameter types V1...Vk, then for each Ui an exact inference (§7.5.2.8) is made from Ui to the corresponding Vi.

# 7.5.2.8 Exact Inferences

An exact inference from a type U to a type V is made as follows:

+   If V is one of the unfixed Xi, then U is added to the set of exact bounds for Xi.

+   Otherwise, sets V1...Vk and U1...Uk are determined by checking if any of the following cases apply:

+   - V is an array type V1[...] and U is an array type U1[...] of the same rank.

+   - V is the type V? and U is the type U?.

+   - V is a constructed type C<V1...Vk> and U is a constructed type C<U1...Uk>.

+   - If any of these cases apply, then an exact inference is made from each Ui to the corresponding Vi.

+   Otherwise, no inferences are made.

# 7.5.2.9 Lower-Bound Inferences

A lower-bound inference from a type U to a type V is made as follows:

+   If V is one of the unfixed Xi, then U is added to the set of lower bounds for Xi.

+   Otherwise, sets U1...Uk and V1...Vk are determined by checking if any of the following cases apply:

+   - V is an array type V1[...] and U is an array type U1[...] (or a type parameter whose effective base type is U1[...]) of the same rank.

+   - V is one of IEnumerable<V>, ICollection<V>, or IList<V> and U is a one-dimensional array type U[] (or a type parameter whose effective base type is U[]).

> VLADIMIR RESHETNIKOV Of course, this bullet (and the corresponding bullet in the next paragraph) mentions interfaces from namespace System.Collections.Generic.