# ## Chapter 13

# # Arrays

An array is a series of variables that are the same of the same type (`int`, `float`, `double`, `char`, and so on). Arrays are held in a computer's memory in a strict linear sequence. An array does not hold anything other than the elements of the specified type, so there is no assigning an array of type `float` and hoping to store a `string` there. Doing so would cause a "type mismatch error" and the program wouldn't compile. To create an array, the programmer types something like this:

```
```
char Scott[5];
```
```

The `char` is the data type for all elements in the array. `Scott` is the name of the array (you can be as creative as you want with the name), and the 5 inside the square brackets represents the size of the array. So `char Scott[5]` can hold 5 pieces of data that are of type `char`.

When trying to visualize an array, think of a rectangle split up into as many pieces as the array has places to hold data. In Figure 13.1, the rectangle has five spaces, each of type `char` awaiting some values.

In order to refer to the individual elements in an array, we start with the number 0 and count upwards. We use `[0]` to access the first element in the array, `[1]` for the second, `[2]` for the third, and so on. In order to read or write certain locations of the array, we state the name of the array and the element we want to access. It should look like this:

```
```
Scott[3] = 'Q';
cout << Scott[3];
```
```

The diagram below depicts how the computer interprets this.