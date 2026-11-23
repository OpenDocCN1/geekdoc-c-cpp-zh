mean that a new variable was created on every call. To make this strategy work, you need to mark the flag as static, as shown in the following implementation of initRandomSeed():

```
void initRandomSeed() {
    static bool initialized = false;
    if (!initialized) {
        srand(int(time(NULL)));
        initialized = true;
    }
}
```

When it is marked with the keyword static, the variable initialized becomes a static local variable, which means that it is accessible only within the body of the function (just like any local variable) but that a single copy of the variable is allocated outside of the stack frame that is shared by all calls to initRandomSeed. The rules of C++ ensure that static local variables are initialized exactly once and, moreover, that the initialization occurs before the function containing them is called for the first time. Defining the initRandomSeed function represents the final step in coding the random.cpp implementation, which appears in Figure 2-14.

My primary goal in going through the code for the random.cpp implementation is not for you to master all of its intricacies. What I hope to do instead is convince you why it is important for you as a client of random.h not to have to understand all those details. The code in random.cpp is subtle and contains many potential pitfalls that are likely to ensnare the casual programmer who tries to implement these functions from scratch. The primary purpose of library interfaces is to hide precisely this sort of complexity. The interface wall protects the client from all sorts of dangers, of the sort that might have been marked with “Here Be Dragons” on medieval maps. These dangers are illustrated in the following diagram, in which the interface wall divides the frontispiece from Thomas More's Utopia (1516) from the seafaring dragon in Charles Gould's Mythical Monsters (1886):

![](bbox=[0.143, 0.65, 0.706, 0.78])