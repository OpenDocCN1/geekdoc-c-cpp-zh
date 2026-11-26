```
colorOfTheChameleonJohn = GREEN;
```

or, in case of an integer,

```
theChameleonJohn.red = 25632;
colorOfTheChameleonJohn = RED;
```

From the value of colorOfTheChameleonJohn we always know the type of value stored in the union. If, after the above statement has been executed, we would assume that the union chameleon theChameleonJohn contains a variable of the double type, we would probably run into a disaster. The allowed union operations and the ways of accessing its components are the same as for the struct. Moreover, it is possible to define structs or arrays of unions. The union construct is not used very often. We quote three cases in which we can be very useful.

+   (1) Sometimes we need to align short words (for example variables of the char type) delimiting long words (for example of the long int type). In this case an array of unions can be the most efficient solution.

+   (2) An unions can be useful to initialize different parts of a large word (consisting, for example, of eight bytes) with variables of shorter sizes (consisting, for example, of a single byte).

+   (3) Sometimes, we might need to communicate an object whose type might depend on the context. For example, depending the result obtained in a function, the function return value might either be a variable of the float type or a variable of the int type.

# Hands on 13.1 - A safe factorial and its logarithm.

![](bbox=[0.13, 0.66, 0.25, 0.71])

The result of a factorial $n!$ can be represented as an integer variable of 64 bits only if $n \le 20$. Write a function that returns a value of the unsigned long long int type containing the factorial, when called with an argument $n \le 20$, while for $n > 20$ it returns a value of the double type containing the factorial logarithm obtained by using the Stirling approximation:

$n! \simeq \sqrt{2\pi} n^{n+\frac{1}{2}} e^{-n}$.

The function, returning a union, should be used by considering these two possibilities.