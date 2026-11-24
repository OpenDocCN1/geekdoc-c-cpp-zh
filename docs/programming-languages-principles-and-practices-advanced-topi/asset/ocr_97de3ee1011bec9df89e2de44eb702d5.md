![](bbox=[0.23, 0.115, 0.76, 0.405])

![](bbox=[0.23, 0.445, 0.76, 0.705])

# Figure 9.4 Two parse trees for the statement if (e1) if (e2) S1 else S2

This ambiguity is called the dangling-else problem. The syntax does not tell us whether an else after two if-statements should be associated with the first or second if. C and Pascal solve this problem by enforcing a disambiguating rule, which works as follows: The else is associated with the closest preceding if that does not already have an else part. This rule is also referred to as the most closely nested rule for if-statements. It states that the second parse tree is the correct one.

The fact that the dangling-else problem arises at all indicates an essential language design problem. This is true for two reasons. First, it makes us state a new rule to describe what is essentially a syntactic feature. Second, it makes the interpretation of the if-statement by the reader more difficult; that is, it