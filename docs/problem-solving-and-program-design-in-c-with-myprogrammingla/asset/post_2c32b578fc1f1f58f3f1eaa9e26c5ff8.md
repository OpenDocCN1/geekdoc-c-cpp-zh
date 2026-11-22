
After execution of the function, x_plus_y[0] will contain the sum of x[0] and y[0], or 3.5; x_plus_y[1] will contain the sum of x[1] and y[1], or 6.7; and so on. Input argument arrays x and y will be unchanged; output argument array x_plus_y will have these new contents:

x_plus_y after call to add_arrays

| 3.5 | 6.7 | 4.7 | 9.1 | 12.2 |
|:---|:---|:---|:---|:---|

### Address-of Operator Not Used

Note carefully that in the call to add_arrays there is no notational difference between the references to input argument arrays x and y and the reference to output argument array x_plus_y. Specifically, the & (address-of) operator is not applied to the name of the output array argument. We discussed earlier the fact that C always passes whole arrays used as arguments by storing the address of the initial array element in the corresponding formal parameter. Since the output parameter arsum is declared with no const qualifier, function add_arrays automatically has access and authority to change the corresponding actual array argument.

### Partially Filled Arrays

Frequently, a program will need to process many lists of similar data; these lists may not all be the same length. In order to reuse an array for processing more than one data set, the programmer often declares an array large enough to hold the largest data set anticipated. This array can be used for processing shorter lists as well, provided that the program keeps track of how many array elements are actually in use.

### EXAMPLE 7.10

The purpose of function fill_to_sentinel is to fill a type double array with data until the designated sentinel value is encountered in the input data. Figure 7.10 shows both the input parameters that fill_to_sentinel requires and the results that are communicated through its output parameters.

When we use an array that may be only partially filled (such as dbl_arr in Fig. 7.10), we must deal with two array sizes. One size is the array's declared size, represented by the input parameter dbl_max, shown in Fig. 7.10. The other is the size counting only the elements in use, represented by the output parameter dbl_size. The declared size is only of interest at the point in a program where the array is being filled, for it is important not to try to store values beyond the array’s bounds. However, once this input step is complete, the array size relevant in the rest of the processing is the number of elements actually filled. Figure 7.11 shows an implementation of function fill_to_sentinel.

### FIGURE 7.10
Diagram of Function fill_to_sentinel

![](img/944e01ebbdc28f505e9d5f582696b394_417_0.png)

### FIGURE 7.11 Function Using a Sentinel-Controlled Loop to Store Input Data in an Array

```c
/*
 * Gets data to place in dbl_arr until value of sentinel is encountered in
 * the input.
 * Returns number of values stored through dbl_size_p.
 * Stops input prematurely if there are more than dbl_max data values before
 * the sentinel or if invalid data is encountered.
 * Pre: sentinel and if valid data is defined and dbl_max is the declared size
 *      of dbl_arr
 */
void
fill_to_sentinel(int dbl_max,    /* input - declared size of dbl_arr   */
                 double sentinel, /* input - end of data value in
                                 input list                    */
                 double dbl_arr[], /* output - array of data            */
                 int *dbl_sizep)   /* output - number of data values
                                    stored in dbl_arr             */
{
   double data;
   int    i,
          status;

  /* Sentinel input loop */
   i = 0;
   status = scanf("%lf", &data);
   while (status == 1 && data != sentinel && i < dbl_max) {
      dbl_arr[i] = data;
      ++i;
      status = scanf("%lf", &data);
   }

   /* Issues error message on premature exit */
   if (status != 1) {
      printf("\n**** Error in data format ****\n");
      printf("*** Using first %d data values ***\n", i);
   } else if (data != sentinel) {
      printf("\n*** Error: too much data before sentinel ***\n");
      printf("*** Using first %d data values ***\n", i);
   }
   /* Sends back size of used portion of array */
   *dbl_sizep = i;
}
```

Figure 7.12 shows a main function that calls fill_to_sentinel. The main function is using batch mode; it issues no prompting message, but it does echo print its input data. Notice that after the call to fill_to_sentinel, the expression used as the upper bound on the subscript variable in the loop that echo prints the data is not the array's declared size, A_SIZE. Rather, it is the variable in_use that designates how many elements of arr are currently filled.

In the call to fill_to_sentinel in Fig. 7.12, we see another example of the difference between the way an array output argument is passed to a function and the way a simple output argument is passed. Both `arr` and `in_use` are output arguments, but the address-of operator `&` is applied only to the simple variable `in_use`. Since `arr` is an array name with no subscript, it already represents an address, the address of the initial array element.

### FIGURE 7.12 Driver for Testing fill_to_sentinel

```c
/* Driver to test fill_to_sentinel function */
#define A_SIZE 20
#define SENT -1.0

int
main(void)
{
    double arr[A_SIZE];
    int in_use, /* number of elements of arr in use */
        i;

    fill_to_sentinel(A_SIZE, SENT, arr, &in_use);

    printf("List of data values\n");
    for (i = 0; i < in_use; ++i)
        printf("%13.3f\n", arr[i]);

    return (0);
}
```

## Stacks

A stack is a data structure in which only the top element can be accessed. To illustrate, the plates stored in the spring-loaded device in a buffet line perform like a stack. A customer always takes the top plate; when a plate is removed, the plate beneath it moves to the top.

- pop remove the top element of a stack
- push insert a new element at the top of the stack

The following diagram shows a stack of three characters. The letter C, the character at the top of the stack, is the only one we can access. We must remove C from the stack in order to access the symbol +. Removing a value from a stack is called **popping the stack**, and storing an item in a stack is called **pushing it onto the stack**.

![](img/944e01ebbdc28f505e9d5f582696b394_420_0.png)

Figure 7.13 shows functions `pop` and `push`. The formal parameter `top` points to the variable that stores the subscript of the element at the top of the stack. Each push operation increments the value pointed to by `top` before storing the new item at the top of the stack (i.e., in element `stack[*top]`). Each pop operation returns the item currently at the top of the stack and then decrements the value pointed to by `top`. The `if` condition in `push` checks that there is room on the stack before storing a new item. The `if` condition in `pop` checks that the stack is not empty before popping it. If the stack is empty, `STACK_EMPTY` (a previously defined constant macro) is returned instead.

We can use the array `s` declared next to store a stack of up to `STACK_SIZE` characters where `s_top` stores the subscript of the element at the top of the stack. Giving `s_top` an initial value of -1 ensures that the first item pushed onto the stack will be stored in the stack element `s[0]`.

```c
char s[STACK_SIZE]; /* a stack of characters */
int s_top = -1; /* stack s is empty */
```

### The statements

```c
push(s, '2', &s_top, STACK_SIZE);
push(s, '+', &s_top, STACK_SIZE);
push(s, 'C', &s_top, STACK_SIZE);
```

create the stack shown earlier where the last character pushed (C) is at the top of the stack (array element `s[2]`).

### FIGURE 7.13 Functions push and pop

```c
void
push(char stack[], /* input/output - the stack */
     char item,   /* input - data being pushed onto the stack */
     int *top,    /* input/output - pointer to top of stack */
     int max_size) /* input - maximum size of stack */
{
    if (*top < max_size - 1) {
        ++(*top);
        stack[*top] = item;
    }
}

char
pop(char stack[], /* input/output - the stack */
    int *top)     /* input/output - pointer to top of stack */
{
    char item; /* value popped off the stack */
    if (*top >= 0) {
        item = stack[*top];
        --(*top);
    } else {
        item = STACK_EMPTY;
    }
    return (item);
}
```

## EXERCISES FOR SECTION 7.5

### Self-Check

- 1. When is it better to pass an entire array of data to a function rather than individual elements?
- 2. Assume a main function contains declarations for three type double arrays— c, d, and e, each with six elements. Also, assume that values have been stored in all array elements. Explain the effect of each valid call to add_arrays (see Fig. 7.8). Explain why each invalid call is invalid.
- a. add_arrays(ari, ar2, c, 6);
- b. add_arrays(c[6], d[6], e[6], 6);
