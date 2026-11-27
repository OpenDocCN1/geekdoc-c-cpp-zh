In Python loops can be traversed using definite, for loops, or indefinite, while loops. The following code shows an example of each:

# Definite Loops:

```
1 nums = range(0,100)
2 for x in nums:
3     print(x)
```

# Indefinite Loops:

```
1 x = 0
2 while x < 100:
3     print(x)
4     x += 1
```

In the first example, we are executing a for loop through a list object, which will print each element in a list. We can loop through a set of numbers or the elements in a data structure. Importantly, use of a definite loop requires us to know before entering the loop the set of values that need to be traversed. In the second example, we used an indefinite while loop in order to to iterate. Here, we can specify an exit condition in the loop without having a set list of values to loop through. This gives us a bit more flexibility, however, as we can update the variables used in the condition within the while code block. The cost of this flexibility is that while loops are not as safe, as there is no guarantee that the exit condition is ever met, which would lead to an infinite loop. Because of this, whenever possible it is recommended to use for loops, and to use while loops only when we can't specify the elements to iterate over beforehand.

# 4.4.7 Working with Strings

Strings are a critical data type in Python that all coders will become intimately familiar with. Being able to transform, parse and create strings are all routine tasks that will come up again and again. In Python, strings are compound data types that consist of smaller strings each containing a single character. The string class in Python has a great deal of useful functionality built into it. For example, it enables us to easily compare strings, concatenate strings and search within a string. An important feature of strings is that they are immutable. This means that they cannot be modified after they have been initialized and we cannot use the [] operator to change a part of a string.

The list below summarizes some of the most common function for manipulating strings:

+   - [] operator : enables us to select part of a string
+   - == operator : enables us to compare strings
+   - + operator : concatenate two strings
+   - in & not in : check if another string is in a string