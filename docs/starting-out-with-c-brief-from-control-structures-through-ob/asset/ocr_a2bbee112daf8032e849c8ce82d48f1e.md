Notice that the following mathematical expression is used as the `sqrt` function's argument:

```
pow(a, 2.0) + pow(b, 2.0)
```

This expression calls the pow function twice: once to calculate the square of a and again to calculate the square of b. These two squares are then added together, and the sum is sent to the sqrt function.

# Random Numbers

Some programming techniques require the use of randomly generated numbers. The C++ library has a function, `rand()`, for this purpose. (`rand()` requires the header file `cstdlib`.) The number returned by the function is an int. Here is an example of its usage:

```
y = rand();
```

After this statement executes, the variable y will contain a random number. In actuality, the numbers produced by `rand()` are pseudorandom. The function uses an algorithm that produces the same sequence of numbers each time the program is repeated on the same system. For example, suppose the following statements are executed.

```
cout << rand() << endl;
cout << rand() << endl;
cout << rand() << endl;
```

The three numbers displayed will appear to be random, but each time the program runs, the same three values will be generated. In order to randomize the results of `rand()`, the `srand()` function must be used. `srand()` accepts an unsigned int argument, which acts as a seed value for the algorithm. By specifying different values, `rand()` will generate different sequences of random numbers.

A common practice for getting unique seed values is to call the time function, which is part of the standard library. The time function returns the number of seconds that have elapsed since midnight, January 1, 1970. The time function requires the `ctime` header, and you pass 0 as an argument to the function. Program 3-26 demonstrates. The program should generate three different random numbers each time it is executed.

# Program 3-26

```
1 // This program demonstrates random numbers.
2 #include <iostream>
3 #include <cstdlib> // For rand and srand
4 #include <ctime> // For the time function
5 using namespace std;
6
7 int main()
8 {
9 // Get the system time.
10 unsigned seed = time(0);
11
12 // Seed the random number generator.
13 srand(seed);
14
```