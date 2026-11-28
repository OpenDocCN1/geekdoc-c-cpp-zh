# **CREATING ARRAYS**

The following declares a variable whose type is an "array of **ints**":

```
```c#
int[] scores;
```
```

The square brackets ( **[** and **]** ) indicate that this variable contains an array of many values rather than just a single one. Square brackets are a common sight when working with arrays. Each array contains only elements of a specific type. The above was an array of **ints**, indicated by **int[]**. You could also call this an **int** array. We could make a **string** array with a type of **string[]** or a **bool** array with a type of **bool[]**.

After declaring an array variable, the next step is to construct a new array to hold our items:

```
```c#
int[] scores = new int[10];
```
```

The **new** keyword creates new things in your program. For the built-in types like **int** and **bool**, the *C#* language has simple syntax for creating new values: literals like **3**, **true**, and "**Hello**". As we begin working with more complex types like arrays, we’ll use **new**. The code above creates a space large enough to hold ten **int** values, hence the **int[10]**. This new collection of numbers is stored in the **scores** variable.

We could have made this array any size we want, but once an array value has been constructed, it can no longer change size. You cannot extend or shrink it. The contents of **scores** cannot be resized. However, we can use **new** a second time to create a second array with more (or fewer) items. We could update **scores** with this new, longer array:

```
```c#
scores = new int[20];
```
```

This is a brand new array using new memory for its contents. The **scores** variable switches to use this new memory instead of the memory of the initial 10-item array. That means any data we may have put in the original 10-item array is still over there, not in this new 20-item array. If we wanted that data in the new array, we would need to copy it over.

In Level 32, we’ll learn about lists. Lists are a much more powerful tool than arrays, and they allow you to add and remove items as needed. Once we learn about lists, we probably won’t use arrays very often. But lists build on top of arrays, so they are still important to know.

# **GETTING AND SETTING VALUES IN ARRAYS**

Let’s look at how to work with specific items within the array. To refer to a specific item in an array, you use the *indexer operator* (**[** and **]**). For example, this code assigns a value to spot #0 in the **scores** array:

```
```c#
scores[0] = 99;
```
```

The number in the brackets is called the *index*. The code above stores the value 99 into **scores** at index 0. This index can be any **int** expression, not just a literal. For example, you could also do this: **scores[someSpot + 1]**.

Perhaps surprisingly, indexing starts at 0 instead of 1. You can think of this as a family tradition; Java, *C++*, and *C* start indexing at 0. Doing so is called *0-based indexing*. Not every programming language works this way, but many do. In *C#*, the first spot is #0.