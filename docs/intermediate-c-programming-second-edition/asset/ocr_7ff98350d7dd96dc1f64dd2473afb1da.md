# Chapter 19

# Linked Lists

This chapter explains how to create a data structure whose size can grow and shrink as needed.

# 19.1 Dynamic Data Structure

The previous chapters described two common ways to allocate memory: The first scenario is static allocation on the stack memory when the sizes are known. If only stack memory is used, memory leak is not possible and this is an advantage. This is an example using stack memory for an array of 100 integers:

```
int arr[100]; // creates an array with 100 elements.
```

In many cases, however, the size of the needed memory is unknown when the program is written. Instead, the size is known after the program starts running. This is the second scenario. An example is shown below, where the size is given by the user:

```
int * arr;
int length;
printf("Please enter the length of the array: ");
scanf("%d", &length);
arr = malloc(length * sizeof(int));
```

This scenario is often used when reading data from a file following these steps (1) Read the file once to determine how much memory is needed. (2) Allocate the required memory. (3) Call fseek to return to the beginning of the file. (4) Read the file again and store the data in the allocated memory. The following code shows an example:

```
char * data;
fseek(fptr, 0, SEEK_END); // go to the end
int length = (int) ftell(fptr); // get the file's length
data = malloc(sizeof(char) * length);
```

This chapter describes another scenario: it is impossible to know the size of data because the size grows and shrinks. Memory must be allocated as needed. When a piece of memory is no longer needed, it is freed. This is a very common scenario. Imagine that you are creating a social network system. How many users will register? It is possible that there will be millions of users but we have no direct control over who signs up. We cannot have a pre-determined number, say five million users, and reject new registrations after there are already five million users. One solution is to allocate enough memory for everyone on earth but this is wasteful. Moreover, users may come and go. Some users register but forget their