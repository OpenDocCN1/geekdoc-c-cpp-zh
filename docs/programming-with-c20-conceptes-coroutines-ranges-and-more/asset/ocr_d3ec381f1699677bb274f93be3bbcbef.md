# Chapter 2

# Coroutines: Suspending functions

A coroutine is a function that can suspend itself. The term coroutine is well-established in computer science since it was first coined in 1958 by Melvin Conway [2]. It is just that C++ needed a very long time to add coroutines as a language feature. In this chapter, we will look at what coroutines are and how they influence and change the way we (can) write code.

# 2.1 Regular functions and their control flow

Before we look at coroutines, let's first have a look at regular functions and their control flow. Because, let's face it, we have written tons of code without coroutines in C++, so to understand what they are for and where they can improve our code, we need to first understand the limits of regular functions.

Consider the following example and think briefly for yourself what is wrong with that small piece of code?

```
for(int i = 0; i < 5; ++i) { UseCounterValue(i); }
```