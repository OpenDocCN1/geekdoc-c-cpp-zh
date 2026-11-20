

![](img/4280821619cd5e3c795c4b5e26f298e0_819_0.png)

Fig. 18.8 | 程序执行栈上的方法调用。

made from within A is a method call B, so the stack frame for method call B is pushed onto the stack on top of the one for method call A. Method call B must execute and complete before method call E is made.

Within method call B, method calls C and D will be made. Method call C is made first, and its stack frame is pushed onto the stack [part (b) of Fig. 18.8]. Method call B has not yet finished, and its stack frame is still on the method-call stack. When method call C executes, it makes no further method calls, but simply returns the value 1. When this method returns, its stack frame is popped off the top of the stack. The method call at the top of the stack is now B, which continues to execute by performing method call D. The stack frame for method call D is pushed onto the stack [part (c) of Fig. 18.8]. Method call D completes without making any more method calls and returns the value 0. The stack frame for this method call is then popped off the stack.

Now, both method calls made from within method call B have returned. Method call B continues to execute, returning the value 1. Method call B completes, and its stack frame is popped off the stack. At this point, the stack frame for method call A is at the top of the stack and the method continues its execution. This method makes method call E, whose stack frame is now pushed onto the stack [part (d) of Fig. 18.8]. Method call E completes and returns the value 1. The stack frame for this method call is popped off the stack, and once again method call A continues to execute.

At this point, method A will not make any other method calls and can finish its execution, returning the value 2 to A's caller (fibonacci(3) = 2). A's stack frame is popped off the stack. The executing method is always the one whose stack frame is at the top of the stack, and the stack frame for that method contains the values of its local variables.

## 18.7 递归与迭代

We've studied methods factorial and fibonacci, which can easily be implemented either recursively or iteratively. In this section, we compare the two approaches and discuss why you might choose one approach over the other in a particular situation.

Both iteration and recursion are based on a control statement: Iteration uses an iteration statement (e.g., for, while or do...while), whereas recursion uses a selection statement (e.g., if, if...else or switch):

- Both iteration and recursion involve iteration: Iteration explicitly uses an iteration statement, whereas recursion achieves iteration through repeated method calls.
- Iteration and recursion each involve a termination test: Iteration terminates when the loop-continuation condition fails, whereas recursion terminates when a base case is reached.
- Iteration with counter-controlled iteration and recursion both gradually approach termination: Iteration keeps modifying a counter until the counter assumes a value that makes the loop-continuation condition fail, whereas recursion keeps producing smaller versions of the original problem until the base case is reached.
- Both iteration and recursion can occur infinitely: An infinite loop occurs with iteration if the loop-continuation test never becomes false, whereas infinite recursion occurs if the recursion step does not reduce the problem each time in a manner that converges on the base case, or if the base case is not tested.

To illustrate the differences between iteration and recursion, let's examine an iterative solution to the factorial problem (Fig. 18.9, lines 10–12). Here we use an iteration statement, rather than a selection statement (Fig. 18.3, lines 7–12). Both solutions use a termination test. In the recursive solution (Fig. 18.3), line 7 tests for the base case. In Fig. 18.9's iterative solution, line 10 tests the loop-continuation condition—if the test fails, the loop terminates. Finally, instead of producing smaller versions of the original problem, the iterative solution uses a counter that is modified until the loop-continuation condition becomes false.

```java
// Fig. 18.9: FactorialCalculator.java
// Iterative factorial method.

public class FactorialCalculator {
// iterative declaration of method factorial
public long factorial(long number) {
long result = 1;

// iteratively calculate factorial
for (long i = number; i >= 1; i--) {
result *= i;
}

return result;
}

public static void main(String[] args) {
// calculate the factorials of 0 through 10
for (int counter = 0; counter <= 10; counter++) {
System.out.printf("%d! = %d%n", counter, factorial(counter));
}
}
}
```

Fig. 18.9 | 迭代阶乘方法。（第 1 部分，共 2 部分）

0! = 1
1! = 1
2! = 2
3! = 6
4! = 24
5! = 120
6! = 720
7! = 5040
8! = 40320
9! = 362880
10! = 3628800

Fig. 18.9 | 迭代阶乘方法。（第 2 部分，共 2 部分）

Recursion has many negatives. It repeatedly invokes the mechanism, and consequently the overhead, of method calls. This iteration can be expensive in terms of both processor time and memory space. Each recursive call causes another copy of the method (actually, only the method's variables, stored in the stack frame) to be created—this set of copies can consume considerable memory space. Since iteration occurs within a method, repeated method calls and extra memory assignment are avoided.

> **软件工程观察 18.1**
> 任何可以用递归解决的问题都可以用迭代解决，反之亦然。当递归方法更自然地反映问题并产生更易于理解和调试的程序时，应优先选择递归方法而非迭代方法。递归方法通常可以用更少的代码行实现。选择递归方法的另一个原因是，迭代方法可能并不明显。

> **性能提示 18.2**
> 当性能至关重要时，你可能想尝试各种迭代和递归方法，看看哪种能实现你的目标。

> **常见编程错误 18.2**
> 意外地让非递归方法直接或通过另一个方法间接调用自身，可能会导致无限递归。

## 18.8 汉诺塔

Earlier in this chapter we studied methods that can be easily implemented both recursively and iteratively. Now, we present a problem whose recursive solution demonstrates the elegance of recursion, and whose iterative solution may not be as apparent.

The Towers of Hanoi is one of the classic problems every budding computer scientist must grapple with. Legend has it that in a temple in the Far East, priests are attempting to move a stack of golden disks from one diamond peg to another (Fig. 18.10). The initial stack has 64 disks threaded onto one peg and arranged from bottom to top by decreasing size. The priests are attempting to move the stack from one peg to another under the constraints that exactly one disk is moved at a time and at no time may a larger disk be placed above a smaller disk. Three pegs are provided, one being used for temporarily holding disks. Supposedly, the world will end when the priests complete their task, so there's little incentive for us to facilitate their efforts.

![](img/4280821619cd5e3c795c4b5e26f298e0_822_0.png)

Fig. 18.10 | 四个盘子的汉诺塔情况。

Let's assume that the priests are attempting to move the disks from peg 1 to peg 3. We wish to develop an algorithm that prints the precise sequence of peg-to-peg disk transfers. If we try to find an iterative solution, we'll likely find ourselves hopelessly “knotted up” in managing the disks. Instead, attacking this problem recursively quickly yields a solution. Moving n disks can be viewed in terms of moving only n – 1 disks (hence the recursion) as follows:

1. Move n – 1 disks from peg 1 to peg 2, using peg 3 as a temporary holding area.
2. Move the last disk (the largest) from peg 1 to peg 3.
3. Move n – 1 disks from peg 2 to peg 3, using peg 1 as a temporary holding area.

The process ends when the last task involves moving n = 1 disk (i.e., the base case). This task is accomplished by moving the disk, without using a temporary holding area.

In Fig. 18.11, method solveTowers (lines 5–22) solves the Towers of Hanoi, given the total number of disks (in this case, three), the starting peg, the ending peg, and the temporary holding peg as parameters:

```java
// Fig. 18.11: TowersOfHanoi.java
// Towers of Hanoi solution with a recursive method.
public class TowersOfHanoi {
   // recursive moves disks between towers
   public static void solveTowers(int disks, int sourcePeg,
      int destinationPeg, int tempPeg) {
      // base case == only one disk to move
      if (disks == 1) {
         System.out.printf("%n%d --> %d", sourcePeg,
            destinationPeg);
         return;
      }
```

Fig. 18.11 | 使用递归方法的汉诺塔解法。（第 1 部分，共 2 部分）

