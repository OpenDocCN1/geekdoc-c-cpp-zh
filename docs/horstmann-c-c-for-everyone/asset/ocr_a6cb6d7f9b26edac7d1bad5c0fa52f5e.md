When K gets the answer from H that K halts when applied to itself, it is programmed to enter an infinite loop. Otherwise K exits. In C++, the program might look like this:

```
int main()
{
 string r = read program input;
 HaltChecker checker;
 if (checker.check(r, r))
 {
 while (true) { }
 // Infinite loop
 }
 else
 return 0;
}
```

Now ask yourself: What does the halt checker answer when asked if K halts when given K as the input? Maybe it finds out that K gets into an infinite loop with such an input. But wait, that can't be right. That would mean that checker.check(r, r) returns false when r is the program code of K. As you can plainly see, in that case, the main function returns, so K didn't get into an infinite loop. That shows that K must check(r, r) should return true. But then the main function doesn't terminate—it goes into an infinite loop. That shows that it is logically impossible to implement a program that can check whether every program halts on a particular input.

It is sobering to know that there are limits to computing. There are problems

lems that no computer program, no matter how ingenious, can answer.

Theoretical computer scientists are working on other research involving the nature of computation. One important question is how difficult it is to solve certain problems. It may be that these problems are intrinsically hard, in which case it would be pointless to try to look for better algorithms. Such theoretical

research can have important practical applications. For example, right now, nobody knows whether the most common encryption schemes used today can be broken by discovering a new algorithm. See Random Fact 8.1 for more information on encryption algorithms. Knowing that no fast algorithms exist for breaking a particular code could make us feel more comfortable about the security of encryption.

| Instruction number | If tape symbol is | Replace with | Then move head | Then go to instruction |
|---|---|---|---|---|
| 1 | 0 | 2 | right | 2 |
| 1 | 1 | 1 | left | 4 |
| 2 | 0 | 0 | right | 2 |
| 2 | 1 | 1 | right | 2 |
| 2 | 2 | 0 | left | 3 |
| 3 | 0 | 0 | left | 3 |
| 3 | 1 | 1 | left | 3 |
| 3 | 2 | 2 | right | 3 |
| 4 | 1 | 1 | right | 5 |
| 4 | 2 | 0 | left | 4 |

![](bbox=[0.36, 0.53, 0.83, 0.67])

# CHAPTER SUMMARY

# Explain the notions of inheritance, base class, and derived class.

+   * A derived class inherits data and behavior from a base class.
+   * You can always use a derived-class object in place of a base-class object.

![](bbox=[0.65, 0.77, 0.9, 0.93])