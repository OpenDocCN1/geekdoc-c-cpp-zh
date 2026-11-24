accumulative function xrev. The latter is not robust (as it does not validate its parameter), nor is it reasonable to expect someone to know that it requires its second parameter to be instantiated to []. The next section will discuss how to restrict the scope of (or encapsulate) xrev so that it can only be used by rev.

# 5.2 Block structure: where expressions

The requirement for encapsulation can be met by binding xrev in the local environment for the function body of rev, such that the existence of xrev is concealed from any other function. In Miranda this may be achieved by using the keyword where as shown in Figure 5.3.

![](bbox=[0.15, 0.35, 0.86, 0.59])

The fact that xrev is bound in the function rev is emphasized by the fact that any attempt to use it on its own will give rise to an error:

```
Miranda xrev [1,2,3] []
UNDEFINED NAME - xrev
```

Use of the keyword where follows the “offside rule” introduced in Chapter 2. It may appear after the function body for any particular pattern and is in scope for that entire function body, including guards, but is not in scope for the function bodies of other patterns for the same function definition. These rules are illustrated in the rest of this section.