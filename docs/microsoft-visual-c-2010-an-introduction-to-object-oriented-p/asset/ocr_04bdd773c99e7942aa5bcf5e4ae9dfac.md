Recall from Chapter 2 that the expression total += purchase uses the shortcut add and assign operator, and that it is equivalent to total = total + purchase. The add and assign operator is most frequently used when a running total is kept.

In the application in Figure 5-16, it is very important that the total1 variable used for accumulation is set to 0 before the loop begins. When it is not, the program will not compile. When total1 is not initialized, it might hold any value. The value could be 0 by chance, but it also could be any other value that happens to be located at the memory address of total1. (For example, by chance, it could hold 1000 and your total would end up $1000 too high.) An unknown value is known as garbage. The C# compiler prevents you from seeing an incorrect total by requiring you to provide a starting value; C# will not use the garbage value that happens to be stored at an uninitialized memory location.

![](bbox=[0.305, 0.385, 0.375, 0.445])

> In the application in Figure 5-16, the total1 variable must be initialized to 0, but the purchase variable is uninitialized. Many programmers would say it makes no sense to initialize this variable because no matter what starting value you provide, the value can be changed by the first input statement before the variable is ever used. As a matter of style, this book will not initialize a variable if the initialization value is never used; doing so might mislead you into thinking the starting value had some purpose.

# & Accumulating Totals

+   1. When totals are accumulated, 1 is added to a variable that represents the total.

+   2. A variable used to hold a total must be set to 0 before it is used to accumulate a total.

+   3. The C# compiler will not allow you to accumulate totals in an uninitialized variable.