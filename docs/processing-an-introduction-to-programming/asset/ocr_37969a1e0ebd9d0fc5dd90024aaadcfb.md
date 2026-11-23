```
void setup()
{
  size(200, 200);
}
```

![](bbox=[0.38, 0.16, 0.61, 0.32])

Let's define and use a function named balloon() that will draw a red balloon on this canvas at a random pixel location:

![](bbox=[0.38, 0.38, 0.61, 0.54])

We'll start the definition of our balloon() function by defining the function header, which, as we know, always requires three items of information:

+   1) The type of value returned.

We do not need this function to return a value, so the return type is void.

```
void
```

+   2) The function name.

The function name will be “balloon.”

```
void balloon
```

+   3) The parameters required.

We’ll define this version of the function so that it doesn’t need us to supply any information in order for the balloon to be drawn. Thus, no parameters are needed, so we simply add an empty pair of parentheses:

```
void balloon ()
```