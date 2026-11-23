massive, nested blocks of code. Ideally, each function should accomplish a single task. Any subtasks of significant complexity should be decomposed into separate functions. For example, if somebody asks you what a function does and you answer, “First it does A, then it does B; then if C, it does D; otherwise, it does E,” you should probably have separate helper functions for A, B, C, D, and E.

Decomposition is not an exact science. Some programmers will say that no function should be longer than a page of printed code. That may be a good rule of thumb, but you could certainly find a quarter-page of code that is desperately in need of decomposition. Another rule of thumb is that if you squint your eyes and look at the format of the code without reading the actual content, it shouldn’t appear too dense in any one area. For example, Figures 3.2 and 3.3 show code that has been purposely blurred so that you don’t focus on the content. It should be obvious that the code in Figure 3.3 has better decomposition than the code in Figure 3.2.

# Decomposition through Refactoring

Sometimes, when you’ve had a few coffees and you’re really in the programming zone, you start coding so fast that you end up with code that does exactly what it’s supposed to do but is far from pretty. All programmers do this from time to time. Short periods of vigorous coding are sometimes the most productive times in the course of a project. Dense code also arises over time as code is modified. As new requirements and bug fixes emerge, existing code is amended with small modifications. The computing term craft refers to the gradual accumulation of small amounts of code that eventually turns a once-elegant piece of code into a mess of patches and special cases.

Refactoring is the act of restructuring your code.

The book Refactoring: Improving the Design of Existing Code, 2nd edition, by Martin Fowler is

```
void someFunction(int arg1, char arg2, Distribution *arg3) {
    argpa->reset(arg1, arg2);
    defd dddt;
    ...
    if (setA == featA as arg1 || arg1->setA) {
        ...
    }
    ...
    // now do something else
    ...
}
```

# FIGURE 3.2

```
void someFunction(int arg1, char arg2, Distribution *arg3) {
    argpa->reset(arg1, arg2);
    ...
    if (setA == featA as arg1 || arg1->setA) {
        ...
    }
    ...
    bool addB() {
        ...
    }
    ...
}
```

# FIGURE 3.3