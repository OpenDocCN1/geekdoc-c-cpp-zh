2. Each stopping case returns the correct value for that case. The only stopping case is power(x, 0). A call of the form power(x, 0) always returns 1, and the correct value for x^0 is 1. So the stopping case returns the correct value.

3. For the cases that involve recursion—if all recursive calls return the correct value, then the final value returned by the function is the correct value. The only case that involves recursion is when n>1. When n>1, power(x, n) returns

```
power(x, n - 1) * x
```

To see that this is the correct value to return, note that: if power(x, n-1) returns the correct value, then power(x, n-1) returns x^(n-1) and so power(x, n) returns

```
x^(n-1) * x, which is x^n
```

and that is the correct value for power(x, n).

That's all you need to check in order to be sure that the definition of power is correct. (This technique is known as mathematical induction, a concept that you may have heard about in a mathematics class. However, you do not need to be familiar with the term in order to use this technique.)

We gave you three criteria to use in checking the correctness of a recursive function that returns a value. Basically, the same rules can be applied to a recursive void function. If you show that your recursive void function definition satisfies the following three criteria, then you will know that your void function performs correctly:

# Criteria for void functions

+   1. There is no infinite recursion.

+   2. Each stopping case performs the correct action for that case.

+   3. For each of the cases that involve recursion: If all recursive calls perform their actions correctly, then the entire case performs correctly.

# CASE STUDY Binary Search—An Example of Recursive Thinking

In this case study we develop a recursive function that searches an array to find out whether it contains a specified value. For example, the array may contain a list of numbers for credit cards that are no longer valid. A store clerk needs to search the list to see if a customer's card is valid or invalid. In Chapter 7 (Display 7.10) we discussed a simple method for searching an array by simply checking every array element. In this section we will develop a method that is much faster for searching a sorted array.

The indexes of the array are the integers 0 through final_index. In order to make the task of searching the array easier, we assume that the array is sorted. Hence, we know the following:

```
a[0] <= a[1] <= a[2] <= ... <= a[final_index]
```