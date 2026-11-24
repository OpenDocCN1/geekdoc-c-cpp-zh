# Table 1.3: Existing concepts in C++20

| Arithmetic concepts | Type concepts | Construction concepts |
| :--- | :--- | :--- |
| integral | same_as | assignable_from |
| signed_integral | derived_from | swappable_with |
| unsigned_integral | convertible_to | destructible |
| floating_point | common_reference_with | constructible_from |
| | common_with | default_initializable |
| | | move_constructible |
| | | copy_constructible |
| Object concepts | Callable concepts | Comparison concepts |
| :--- | :--- | :--- |
| movable | invocable | equality_comparable |
| copyable | regular_invocable | equality_comparable_with |
| semiregular | predicate | totally_ordered |
| regular | relation | strict_weak_order |
| | equivalence_relation | |

# Cliff notes

+   * `constexpr` function can be called in a nested requirement, but the parameters shall not be from the parameter list of a requires-expression.
+   * A concept always yields a boolean value, never a type.
+   * The compiler injects missing template arguments if the compiler can deduce them from left to right.
+   * A `constexpr` function can be called in a nested requirement, but the parameters shall not be from the parameter list of a requires-expression.
+   * Remember, a requires-clause and a requires-expression are two different things.
+   * Always test your requirements. Otherwise, the errors you are getting are hard to track to the root cause.