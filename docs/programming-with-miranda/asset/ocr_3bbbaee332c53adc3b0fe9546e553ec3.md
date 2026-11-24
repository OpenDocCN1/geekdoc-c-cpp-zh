There is no need to manage storage, no danger of forgetting to initialize or increment variables and no need to worry about where the results are kept! The code is clearly much nearer to the specification—indeed sometimes functional programs are considered as “executable specifications” (Turner, 1985a).

The functional style is also more flexible. For example, changing the Modula-2 code to select all items not equal to “fred” from a sequence of strings requires writing a new function—even though the structure of the solution is identical. Changing the functional code is straightforward.⁵

```
filter (notequal "fred") string_sequence
```

Finally, there is the question of efficiency. It is claimed that the higher the level of the programming language (that is, the further away from the hardware model), the less efficient the language is in terms of speed and memory utilization. To a certain extent this may be true, ⁶ however two very important points are worth making:

+   1. The first concern of a programmer is that a a program is written on time and is correct: performance is generally a secondary concern.
+   
+   2. Functional languages are not tied to the von Neuman architecture (Backus 1978). This facilitates implementations on other hardware configurations such as multi-processors.

Consider the following:

```
sumofsquares := square (x) + square (y)
```

In an imperative language it is necessary to have an ordering of instructions; typically square (x) is executed before square (y). Logically, however, it does not matter whether square (x) is executed first or second; actually both square (x) and square (y) could be calculated simultaneously. The very fact that functional languages are not based on any particular hardware conceptual model helps them to take advantage of parallel and multi-processor hardware (Peyton Jones, 1987; Kelley, 1989). In summary, the programmer is freed from the burden of implementation.⁷

However, the above discussion should not lead the reader to the idea that functional languages are the cure for all programming evils. There is still the need to