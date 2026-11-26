```
unsigned long long int factorial(unsigned int n) {
if (n == 0) return 1;
return n * factorial(n - 1);
}
```

# Listing 13.6 Computing the factorial with a recursive function.

The key is the mathematical identity n! = n · (n − 1)! . When called with a positive integer, the function calls itself until it is called with the value zero. In the latter case, it returns one. So, when the function is called with argument 2 it returns in turn 2 = 2 · 1, when called with argument 3 it returns 6 = 3 · 2 and so on. A specific situation defines the condition ending the recursive chain, which in this case is the call to the function with argument equal to zero. Without this termination condition (or if the condition is wrong or never encountered) the function will call itself until it fills the computer memory and blocks it. A function like ours, based on variables of the unsigned long long int type, can compute factorials up to n = 20, i.e., until the result representation takes more than 64 bits. This is why the argument can be of the unsigned int type, which is sufficiently large.

A recursive function calling itself is completely analogous to calling a new function. The whole scope (local variables, parameters) must be stored, such that it can be recovered when returning to the calling function. An instructive way to think of a recursive function which is called many times is as if we wrote the function the same number of times, reproducing the same number of lines of code for each call to the function. In practice this is obviously not possible, given that a function could call itself recursively hundreds of times (and that we do not know this number a priori). Still, it helps us to figure out how complex this mechanism is. One of the main contexts in which a recursion is applied are tree-like data structures, which we discuss in Section 13.2.3.

# 13.2.3 Binary trees and dictionaries

The way we built the list in Section 13.2.1, storing one by one the (non repeated) words found in the text, may be very slow to sort. As the number of words increases, organizing the list, to sort it in alphabetic order for example, takes a large amount of computer resources. In the third part of this textbook, we analyze scaling laws describing how the execution time grows in function of the size of the input, which in this case is the number