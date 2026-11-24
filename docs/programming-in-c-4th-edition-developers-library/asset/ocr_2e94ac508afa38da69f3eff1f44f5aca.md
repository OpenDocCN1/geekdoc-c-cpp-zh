```
#include <stdio.h>

void test (int *int_pointer)
{
    *int_pointer = 100;
}

int main (void)
{
    void test (int *int_pointer);
    int i = 50, *p = &i;

    printf ("Before the call to test i = %i\n", i);

    test (p);
    printf ("After the call to test i = %i\n", i);

    return 0;
}
```

# Program 10.8 Output

Click here to view code image

```
Before the call to test i = 50
After the call to test i = 100
```

The function test() is defined to take as its argument a pointer to an integer. Inside the function, a single statement is executed to set the integer pointed to by int_pointer to the value 100.

The main() routine defines an integer variable i with an initial value of 50 and a pointer to an integer called p that is set to point to i. The program then displays the value of i and calls the test() function, passing the pointer p as the argument. As you can see from the second line of the program's output, the test() function did, in fact, change the value of i to 100.

Now consider Program 10.9.

# Program 10.9 Using Pointers to Exchange Values

Click here to view code image

```
// More on pointers and functions

#include <stdio.h>

void exchange (int * const pint1, int * const pint2)
{
```