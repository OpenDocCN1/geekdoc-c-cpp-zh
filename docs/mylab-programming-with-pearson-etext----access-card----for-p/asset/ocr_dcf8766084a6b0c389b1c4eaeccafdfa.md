![](bbox=[0.08, 0.05, 0.22, 0.16])

> > It is a capital mistake to theorize before one has data.
> 
> SIR ARTHUR CONAN DOYLE, Scandal in Bohemia (Sherlock Holmes)

# ## INTRODUCTION

An array is used to process a collection of data all of which is of the same type, such as a list of temperatures or a list of names. This chapter introduces the basics of defining and using arrays in C++ and presents many of the basic techniques used when designing algorithms and programs that use arrays.

# ## PREREQUISITES

This chapter uses material from Chapters 2 through 6.

# ## 7.1 INTRODUCTION TO ARRAYS

Suppose we wish to write a program that reads in five test scores and performs some manipulations on these scores. For instance, the program might compute the highest test score and then output the amount by which each score falls short of the highest. The highest score is not known until all five scores are read in. Hence, all five scores must be retained in storage so that after the highest score is computed each score can be compared to it.

To retain the five scores, we will need something equivalent to five variables of type int. We could use five individual variables of type int, but five variables are hard to keep track of, and we may later want to change our program to handle 100 scores; certainly, 100 variables are impractical. An array is the perfect solution. An array behaves like a list of variables with a uniform naming mechanism that can be declared in a single line of simple code. For example, the names for the five individual variables we need might be score[0], score[1], score[2], score[3], and score[4]. The part that does not change—in this case, score—is the name of the array. The part that can change is the integer in the square brackets, [ ].

# ## Declaring and Referencing Arrays

In C++, an array consisting of five variables of type int can be declared as follows:

```
```
int score[5];
```
```

This declaration is like declaring the following five variables to all be of type int: