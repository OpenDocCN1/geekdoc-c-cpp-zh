# 5.3.2 WRITING AND RUNNING UNIT TESTS

In this chapter, we will cover how to write and run simple unit tests using the Check framework. To demonstrate this, we'll create a simple C program that includes a function to test, and then write a test for it.

# Writing a Simple C Program

Let's create a simple C program that calculates the factorial of an integer. Save this as `factorial.c`:

```
#include "factorial.h"
long factorial(int n) {
if(n < 0) {
return -1;
}
if(n == 0) {
return 1;
} else {
return n * factorial(n-1);
}
}
```

And the associated header file `factorial.h`: