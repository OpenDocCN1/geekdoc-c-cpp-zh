# 2.11 Exercises

+   1. $\alpha$-convert the outer-most x to y in the following $\lambda$ calculus expressions, if possible:
+   (a) $\lambda x.(\lambda x.x x)$
+   (b) $\lambda x.(\lambda x.y y)$

+   2. $\beta$-reduce the following $\lambda$ calculus expressions, if possible:
+   (a) $(\lambda x.\lambda y.(y x) (y w))$
+   (b) $((\lambda x.(x x)) \lambda x.(x x))$

+   3. Simulate the execution of `square` in Oz, using the definition of `RCurry` given in section 2.9.1.

+   4. Using the number representation in section 2.9.2, define functions `Plus`, `PlusC` (its curried version) in Oz, and test them using Mozart (Oz's run-time system).

+   5. Write a function composition combinator in the $\lambda$ calculus.

+   6. Define a curried version of `compose` in Oz, `ComposeC`, without using the `Curry` combinator. Hint: It should look very similar to the $\lambda$ calculus expression from exercise 5.

+   7. $\eta$-reduce the following $\lambda$ calculus expressions, if possible:
+   (a) $\lambda x.(\lambda y.x x)$
+   (b) $\lambda x.(\lambda y.y x)$

+   8. Use $\eta$-reduction to get from the applicative order Y combinator to the normal order Y combinator.

+   9. What would be the effect of applying the reverse currying combinator, `RCurry`, to the function composition combinator?

```
Compose = fun {$ F G}
    fun {$ X}
    {F {G X}}
    end
end
```

Give an example of using the {RCurry Compose} function.

+   10. Give an alternative representation of numbers in the $\lambda$ calculus. Test your representation using Oz. Hint: Find out about Church numerals.

+   11. Define a + operation for your representation of numbers from the preceding exercise. Test your addition operation in Oz.

+   12. Give an alternative representation of booleans in the $\lambda$ calculus. Test your representation using Oz. Hint: One possibility is to use $\lambda x.x$ for true and $\lambda x.\lambda x$ for false. You need to figure out how to define if.