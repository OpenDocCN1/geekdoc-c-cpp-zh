
## Initializing the random number seed

Unfortunately, the implementations of the `randomInteger`, `randomReal`, and `randomChance` functions from the preceding section don't quite work in exactly the way clients would want. The problem is that—far from producing unpredictable results—programs that use them always produce exactly the same results. If, for example, you were to run the `Craps` program twenty times in succession, you would see exactly the same output each time. So much for randomness.

To figure out why the implementation is behaving in this way, it helps to go back to the `RandTest` program and run it again. This time, the output is

![](img/0b1a45d6f24e03accf8c3b950de16661_113_0.png)

The output is the same as the first time around. In fact, the `RandTest` program produces the same output `every` time because the designers of the C++ library (and the earlier C libraries on which these libraries are based) decided that `rand` should return the `same` random sequence each time a program is run.

At first, it may be hard to understand why a function that is supposed to return a random number would always return the same sequence of values. After all, deterministic behavior of this sort seems to run counter to the whole idea of randomness. There is, however, a good reason behind this behavior: programs that behave deterministically are easier to debug.

To get a sense of why such repeatability is important, suppose you have written a program to play an intricate game, such as Monopoly. As is always the case with newly written programs, the odds are good that your program will have a few bugs. In a complex program, bugs can be relatively obscure, in the sense that they only occur in rare situations. Suppose you are playing the game and discover that the program is starting to behave in a bizarre way. As you begin to debug the program, it would be very convenient if you could regenerate the same state and take a closer look at what is going on. Unfortunately, if the program is running in a random way, a second run of the program will behave differently from the first. Bugs that showed up the first time may not occur on the second pass. The designers of the original C libraries therefore concluded that it had to be possible to use rand in a deterministic way in order to support debugging.

At the same time, it also has to be possible to use rand so that it doesn’t always deliver the same results. To understand how to implement this behavior, it helps to understand how rand works internally. The rand function generates each new random value by applying a set of mathematical calculations to the last value it produced. Because you don’t know what those calculations are, it is best to think of the entire operation as a black box where old numbers go in on one side and new pseudorandom numbers pop out on the other. Since the first call to rand produces the value 1103527590, the second call to rand corresponds to putting 1103527590 into one end of the black box and having 377401575 pop out on the other side:

![](img/0b1a45d6f24e03accf8c3b950de16661_114_0.png)

On the next call to rand, the implementation puts 377401575 into the black box, which returns 662824084:

![](img/0b1a45d6f24e03accf8c3b950de16661_114_1.png)

This same process is repeated on each call to rand. The computation inside the black box is designed so that (1) the numbers are uniformly distributed over the legal range, and (2) the sequence goes on for a long time before it begins to repeat.

But what about the first call to rand—the one that returns 1103527590? The implementation must have a starting point. There must be an integer s0 that goes into the black box and produces 1103527590:

![](img/0b1a45d6f24e03accf8c3b950de16661_114_2.png)

This initial value—the value that is used to get the entire process started—is called the seed for the random number generator. In the <cstdlib> library, you can set that seed explicitly by calling srand(seed).

As you know from many runs of the RandTest program, the C++ library sets the initial seed to a constant value every time a program is started, which is why rand always generates the same sequence of values. That behavior, however, makes sense only during the debugging phase. Most modern languages change the default behavior so that the functions in the random-number library return different results on each run unless the programmer specifies otherwise. That design is considerably simpler for clients, and it makes sense to incorporate that design change into the random.h interface. It is still necessary to allow clients to generate a repeatable sequence of values, because doing so simplifies the debugging process.

The need to provide that option is the reason for the inclusion in the interface of the setRandomSeed function. During the debugging phase, you can add the line

```
setRandomSeed(1);
```

at the beginning of the main program. The calls to the other entries exported by the random.h interface will then produce the repeatable sequence of values generated by using 1 as the initial seed. When you are convinced that the program is working, you can remove this line to restore unpredictable behavior.

To implement this change, the functions randomInteger, randomReal, and randomChance must first check to see whether the random number seed has already been initialized and, if not, set it to some starting value that would be difficult for users to predict, which is usually taken from the value of the system clock. Because that value is different each time you run a program, the random number sequence changes as well. In C++, you can retrieve the current value of the system clock by calling the function time and then converting the result to an integer. This technique allows you to write the following statement, which has the effect of initializing the pseudorandom number generator to an unpredictable point:

```
rand(int(time(NULL)));
```

Although it requires only a single line, the operation to set the random seed to an unpredictable value based on the system clock is quite obscure. If this line were to appear in the client program, the client would have to understand the concept of a random number seed, along with the functions rand and time and the constant NULL (which you won't learn about until Chapter 11). To make things as easy as possible for the client, you need to hide this complexity away.

The situation becomes even more complicated, however, when you realize that this initialization step must be performed once—and only once—before delivering up the results of any of the other functions. To ensure that the initialization code is not executed more than once, you need to declare a variable to keep track of whether that initialization has been performed. The most difficult implementation decision in the random library is figuring out where to declare that variable. Declaring it as a global leads to significant problems, primarily because C++ does not specify the order in which global variables are initialized. If you declare other global values whose initial values were produced by the random-library library, there would be no way to ensure that the initialization flag had been set correctly.

In C++, the strategy that guarantees the initialization flag is set correctly is to declare the initialization flag inside the context of the function that checks to see whether the necessary initialization has already been performed. That variable, however, can't be declared as a traditional local variable, because doing so would mean that a new variable was created on every call. To make this strategy work, you need to mark the flag as static, as shown in the following implementation of initRandomSeed():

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

![](img/0b1a45d6f24e03accf8c3b950de16661_116_0.png)
