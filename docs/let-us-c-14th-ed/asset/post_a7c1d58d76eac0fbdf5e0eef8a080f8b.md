
- (d) External storage class

Let us examine these storage classes one by one.

## Automatic Storage Class

The features of a variable defined to have an automatic storage class are as under:

| Storage | Memory. |
|---|---|
| Default value | An unpredictable value, often called a garbage value. |
| Scope | Local to the block in which the variable is defined. |
| Life | Till the control remains within the block in which the variable is defined. |

Following program shows how an automatic storage class variable is declared, and the fact that if the variable is not initialized, it contains a garbage value.

```c
#include <stdio.h>
int main()
{
    auto int i, j;
    printf("%d %d\n", i, j);
    return 0;
}
```

The output of the above program could be...

```
1211 221
```

where, 1211 and 221 are garbage values of i and j. When you run this program, you may get different values, since garbage values are unpredictable. So always make it a point that you initialize the automatic variables properly, otherwise you are likely to get unexpected results. Note that the keyword for this storage class is **auto**, and not automatic.

Scope and life of an automatic variable is illustrated in the following program.

```c
#include <stdio.h>
int main()
{
    auto int i = 1;
    {
        auto int i = 2;
        {
            auto int i = 3;
            printf("%d", i);
        }
        printf("%d", i);
    }
    printf("%d\n", i);
    return 0;
}
```

The output of the above program would be:

3 2 1

Note that the Compiler treats the three i's as totally different variables, since they are defined in different blocks. All three i's are available to the innermost printf(). This is because the innermost printf() lies in all the three blocks (a block is all statements enclosed within a pair of braces) in which the three i's are defined. This printf() prints 3 because when all three i's are available, the one which is most local (nearest to printf()) is given a priority.

Once the control comes out of the innermost block, the variable i with value 3 is lost, and hence the i in the second printf() refers to i with value 2. Similarly, when the control comes out of the next innermost block, the third printf() refers to the i with value 1.

Understand the concept of life and scope of an automatic storage class variable thoroughly before proceeding with the next storage class.

## Register Storage Class

The features of a variable defined to be of register storage class are as under:

- Storage: CPU registers.
- Default value: Garbage value.
- Scope: Local to the block in which the variable is defined.
- Life: Till the control remains within the block in which the variable is defined.

A value stored in a CPU register can always be accessed faster than the one that is stored in memory. Therefore, if a variable is used at many places in a program, it is better to declare its storage class as register. A good example of frequently used variables is loop counters. We can name their storage class as register.

```c
#include <stdio.h>
int main()
{
    register int i;
    for (i = 1; i <= 10; i++)
        printf("%d\n", i);
    return 0;
}
```

Here, even though we have declared the storage class of i as register, we cannot say for sure that the value of i would be stored in a CPU register. Why? Because the number of CPU registers are limited, and they may be busy doing some other task. What happens in such an event... the variable works as if its storage class is auto.

Not every type of variable can be stored in a CPU register. For example, if the microprocessor has 16-bit registers then they cannot hold a float value or a double value, which require 4 and 8 bytes respectively. However, if you use the register storage class for a float or a double variable, you won't get any error messages. All that would happen is the compiler would treat the variables to be of auto storage class.

## Static Storage Class

The features of a variable defined to have a static storage class are as under:

- Storage: Memory.
- Default value: Zero.
- Scope: Local to the block in which the variable is defined.
- Life: Value of the variable persists between different function calls.

Compare the two programs and their output given in Figure 11.3 to understand the difference between the automatic and static storage classes.

The programs in Figure 11.3 consist of two functions main() and increment(). The function increment() gets called from main() thrice. Each time it prints the value of i and then increments it. The only difference in the two programs is that one uses an auto storage class for variable i, whereas the other uses static storage class.

| Auto Storage Class | Static Storage Class |
|---|---|
| #include <stdio.h><br>void increment();<br>int main()<br>{<br>    increment();<br>    increment();<br>    increment();<br>    return 0;<br>}<br>void increment()<br>{<br>    auto int i = 1;<br>    printf("%d\n", i);<br>    i = i + 1;<br>}<br> | #include <stdio.h><br>void increment();<br>int main()<br>{<br>    increment();<br>    increment();<br>    increment();<br>    return 0;<br>}<br>void increment()<br>{<br>    static int i = 1;<br>    printf("%d\n", i);<br>    i = i + 1;<br>}<br> |
| The output of the above programs would be:<br>1<br>1<br>1<br>1 | The output of the above programs would be:<br>1<br>2<br>3 |

### Figure 11.3

Like auto variables, static variables are also local to the block in which they are declared. The difference between them is that static variables don't disappear when the function is no longer active. Their values persist. If the control comes back to the same function again, the static variables have the same values they had last time around.

In the above example, when variable i is auto, each time increment() is called, it is re-initialized to one. When the function terminates, i vanishes and its new value of 2 is lost. The result: no matter how many times we call increment(), i is initialized to 1 every time.

On the other hand, if i is static, it is initialized to 1 only once. It is never initialized again. During the first call to increment(), i is incremented to 2. Because i is static, this value persists. The next time increment() is called, i is not re-initialized to 1; on the contrary, its old value 2 is still available. This current value of i (i.e. 2) gets printed and then i = i + 1 adds 1 to i to get value of 3. When increment() is called the third time, the current value of i (i.e. 3) gets printed and once again i is incremented. In short, if the storage class is static, then the statement static int i = 1 is executed only once, irrespective of how many times the same function is called.

Consider one more program.

```c
#include <stdio.h>

int *fun();
int main()
{
    int *j;
    j = fun();
    printf("%d\n", *j);
    return 0;
}

int *fun()
{
    int k = 35;
    return (&k);
}
```

Here we are returning an address of k from fun() and collecting it in j. Thus j becomes pointer to k. Then using this pointer we are printing the value of k. This correctly prints out 35. Now try calling any function (even printf()) immediately after the call to fun(). This time printf() prints a garbage value. Why does this happen? In the first case, when the control returned from fun() though k went dead it was still left on the stack. We then accessed this value using its address that was collected in j. But when we precede the call to printf() by a call to any other function, the stack is now changed, hence we get the garbage value. If we want to get the correct value each time then we must declare k as static. By doing this when the control returns from fun(), k would not die.

All this having been said, a word of advice—avoid using static variables unless you really need them. Because their values are kept in memory when the variables are not active, which means they take up space in memory that could otherwise be used by other variables.

## External Storage Class

The features of a variable whose storage class has been defined as external are as follows:

| Feature | Description |
|---|---|
| Storage | Memory. |
| Default value | Zero. |
| Scope | Global. |
| Life | As long as the program’s execution doesn’t come to an end. |

External variables differ from those we have already discussed in that their scope is global, not local. External variables are declared outside all functions, yet are available to all functions that care to use them. Here is an example to illustrate this fact.

```c
#include <stdio.h>

int i;
void increment();
void decrement();

int main()
{
    printf("\n%i = %d", i);
    increment();
    increment();
}
```
