handfuls of different pencils and pens, you find the crayon you want and stop looking through the rest of your bin. You've just used a jump statement and returned to your work with the colored crayon of your desire.

The keywords break and continue come in particularly handy when sorting through a list of objects. Like return, these keywords stop the function from further execution or they jump to a different part of the same function. return has the additional feature of coming out of a function with a value. We have looked at these keywords briefly before, but it's important to get a better understanding of break, continue, and return in use.

The keyword continue restarts a loop from the top and then continues the function again, whereas break stops the block of code in it's altogether.

# ## 5.7.1 Return

We need to love the return keyword. This keyword turns a function into data. There are a couple of conditions that need to be met before this will work. So far, we've been using the keyword void to declare the return type of a function. This looks like the following code fragment.

```
```
void Function()
{
}
```
```

In this case, using return will be simple.

```
```
void MyFunction()
{
    // code here...
    return;
}
```
```

This function returns void. This statement has a deeper meaning. Returning a value makes a lot more sense when a real value, something other than a void, is actually returned. Let's look at a function that has more meaning.

The keyword void at the beginning of the function declaration means that this function does not have a return type. If we change the declaration, we need to ensure that there is a returned value that matches the declaration. This can be as simple as the following code fragment.

```
```
int MyIntFunction()
{
    //return 1.0f;
    return 1; // 1 is an int
}
```
```

This function returns int. Declaring a function with a return value requires that the return type and the declaration match. When the function is used, it should be treated like a data type that matches the function's return type.