
can deposit results into the caller's arguments is to use the addresses of those arguments. Remember that stream objects passed as parameters must be reference types.

Sometimes it is tempting to skip the interface design step when writing a module, letting it communicate with other modules by referencing global variables. Don't! Without the interface design step, you would actually be creating a poorly structured and undocumented interface. Except in well-justified circumstances, the use of global variables is a poor programming practice that can lead to program errors. These errors are extremely hard to locate and usually take the form of unwanted side effects.

## Side Effects

Suppose you made a call to the sqrt library function in your program:

```
y = sqrt(x);
```

![](img/072322c3be4443731901ac3fb2a79d1a_444_0.png)

Side effects are sometimes caused by a combination of reference parameters and careless coding in a function. Perhaps an assignment statement in the function stores a temporary result into one of the reference parameters accidentally changing the value of an argument back in the calling code. As we mentioned earlier, use of value parameters avoids this type of side effect by preventing the change from reaching the argument. We saw these errors demonstrated in the last Software Maintenance Case Study.

Side effects also can occur when a function accesses a global variable. For example, forgetting to declare a local variable that has name precedence over a global variable with the same name is another source of side-effect errors. While you may think the function is accessing a local variable, it is actually changing a global variable. The error doesn't appear until after the function returns and main or some other function makes use of the value left in the global variable. Because of how nonlocal scope works in C++, every function interface has the potential to produce this kind of unintended side effect.

The symptoms of side-effect errors are especially misleading about their source because the trouble shows up in one part of the program when it really is caused by something in another part that may be completely unrelated. Every programmer has had the experience of spending several days attempting to isolate a bug that makes no sense at all, and even seems to violate the rules of the programming language. When you begin to think that an error must be the compiler's fault, it's a good bet that you're really looking at a side-effect bug!

Given their challenging nature, avoiding such errors is extremely important. The only external effect that a module should have is to transfer information through the well-structured interface of the parameter list (see FIGURE 9.2). To be more explicit: The only variables used in a module should be either parameters or local. In addition, incoming-only parameters should be value parameters. If these steps are taken, then each module is essentially isolated from other parts of the program and side effects cannot occur. When a module is free of side effects, we can treat it as an independent module and reuse it in other programs. It is hazardous or impossible to reuse modules with side effects.

![](img/072322c3be4443731901ac3fb2a79d1a_445_0.png)

The following program, called Trouble, runs but produces incorrect results because of global variables and side effects:

```cpp
// This is an example of poor program design, which
// causes an error when the program is executed
****************************************************************
#include <iostream>
using namespace std;

void CountInts();

int count;
int intVal; // Holds one input integer

int main()
{
    count = 0;
    cin >> intVal;
    while (cin)
    {
        count++;
        CountInts();
        cin >> intVal;
    }
    cout << count << " lines of input processed." << endl;
    return 0;
}

//************************************************
void CountInts()
// Counts the number of integers on one input line (where 99999
// is a sentinel on each line) and prints the count
// Note: main() has already read the first integer on a line
{
 count = 0; // Side effect
 while (intVal != 99999)
 {
 count++; // Side effect
 cin >> intVal;
 }
 cout << count << " integers on this line." << endl;
}
```

Program Trouble is supposed to count and print the number of integers on each line of input. As a final output, it should print the number of lines. But each time the program is run, it reports that the number of lines of input is the same as the number of integers in the last line. Your first thought would be to look closely at `main` for a logic error in keeping track of the number of lines. But the algorithm in `main` is fine. Where could the bug be? The problem is that the `CountInts` function uses the global variable `count` to store the number of integers on each input line. The programmer probably intended to declare a local variable called `count` and forgot.

Furthermore, there is no reason for `count` to be a global variable. If a local variable `count` had been declared in `main`, then the compiler would have reported that `CountInts` was using an undeclared identifier. With local variables called `count` declared in both `main` and `CountInts`, the program works correctly. There is no conflict between the two variables, because each is visible only inside its own block.

This side-effect error was easy to locate because we had just one other function to examine. Of course, in a program with hundreds of functions, it would be much more challenging to determine which one was causing `main` to behave strangely.

The `Trouble` program also demonstrates one common exception to the rule of not accessing global variables. Technically, `cin` and `cout` are global objects declared in the header file `iostream`. The `CountInts` function reads and writes directly to these streams. To be absolutely correct, `cin` and `cout` should be passed as arguments to the function. However, `cin` and `cout` are fundamental I/O facilities supplied by the standard library, and by convention C++ functions access them directly.

## Global Constants

Contrary to what you might think, it is acceptable to reference named constants globally. Because the values of global constants cannot be changed while the program is running, no side effects can occur.

There are two advantages to referencing constants globally: ease of change and consistency. If you need to change the value of a constant, it's easier to change only one global declaration than to change a local declaration in every function. By declaring a constant in only one place, we also ensure that all parts of the program use exactly the same value.

This is not to say that you should declare *all* constants globally. If a constant is needed in only one function, then it makes sense to declare it locally within that function.

At this point, you may want to turn to the Problem-Solving Case Study at the end of this chapter, which further illustrates interface design and the use of value and reference parameters.

## MAY WE INTRODUCE Ada Lovelace

![](img/072322c3be4443731901ac3fb2a79d1a_447_0.png)

On December 10, 1815 (the same year in which George Boole was born), a daughter—Augusta Ada Byron—was born to Anna Isabella (Annabella) Byron and George Gordon, Lord Byron. In England at that time, Byron’s fame derived not only from his poetry, but also from his wild, scandalous behavior. The marriage was strained from the beginning, and Annabella left Byron shortly after Ada’s birth. By April 1816, the two had signed separation papers. Byron left England, never to return. Throughout the rest of his life, he regretted being unable to see his daughter. At one point, he wrote of her:

> I see thee not. I hear thee not.
> But none can be so wrapt in thee.

Before he died in Greece at age 36, he exclaimed, “Oh my poor dear child! My dear Ada! My God, could I but have seen her”

Meanwhile, Annabella, who would eventually become a baroness in her own right, and who was educated as both a mathematician and a poet, carried on with Ada’s upbringing and education. Annabella gave Ada her first instruction in mathematics, but it soon became clear that Ada was gifted in the subject and should receive more extensive tutoring. Ada received further training from Augustus De Morgan, famous today for one of the basic theorems of Boolean algebra (DeMorgan’s law). The mathematical training continued until Ada was age 18. Ada had also demonstrated an interest in mechanical devices and was building detailed models.

When she was 18, Ada visited the Mechanics Institute to hear Dr. Dionysius Lardner’s lectures on the Difference Engine, a mechanical calculating machine being built by Charles Babbage. She became so interested in the device that she arranged to be introduced to Babbage. It was said that, upon seeing Babbage’s machine, Ada was the only person in the room to understand immediately how it worked and to recognize its significance. Ada and Charles Babbage became lifelong friends. She worked with him, helping to document his designs, translating writings about his work, and developing programs for his machines. In fact, today Ada is recognized as the first computer programmer in history, and the modern Ada programming language is named in her honor.

When Babbage designed his Analytical Engine, Ada foresaw that it could go beyond arithmetic computations and become a general manipulator of symbols, and therefore, would have far-reaching capabilities. She even suggested that such a device could eventually be programmed with rules of harmony and composition so that it could produce “scientific” music. In effect, Ada foresaw the field of artificial intelligence more than 150 years ago.
