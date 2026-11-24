```
if(has_value) { value.as() --> T(); }
}

if not trivially destructible and has Release method
~optional() requires(not std::is_trivially_destructible_v<T> and
HasRelease<T>)
{
if(has_value) {
value.as() --> Release();
value.as() --> T();
}
}

~optional() = default;
```

Sadly, this doesn't compile. The compiler ends up finding two destructors, 4 and 5. The reason is that both requires-clauses yield true, and both destructors are constrained. Before, we had the case of a constrained and an unconstrained one. One way to handle this is to write mutually exclusive requires-clause s. We add to destructor A in the requires-clause a not HasRelease<T>. For this example, this may be a way to go, as the number of constraints is still low. For more complex examples, this for sure blows up.

But there is this most and least constrained thing, so let's look into this. For the constraint evaluation, one constraint can subsume another constraint. Consider concepts a and b, and least and most constrained combinations of these. Using boolean algebra, we can formulate the following:

\(a \land (a \lor b) = a \lor b\) (1.1)
\(a \lor (a \land b) = a\) (1.2)

In Eq. (1.1) \(a \lor b\) subsumes \(a\), while in Eq. (1.2) \(a\) subsumes \(a \land b\).

Constraint subsumption works only with concepts. This is a strong case for defining named concepts instead of applying requires-clause s. To solve the situation with the destructors, we need to define a second concept NotDestructible and replace the type-trait in the requires-clause requires-clause s with that. Now we have concepts in the requires-clause, which enables the compiler to do constraint sub-