![](bbox=[0.31, 0.14, 0.81, 0.35])

Figure 11.12 Effect sketch for CppClass.

![](bbox=[0.31, 0.44, 0.81, 0.66])

Figure 11.13 Effect sketch for Changed CppClass.

It's just a small change, but it's a pretty significant one. The getInterface method now uses getDeclaration internally. We end up exercising getDeclaration whenever we test getInterface.