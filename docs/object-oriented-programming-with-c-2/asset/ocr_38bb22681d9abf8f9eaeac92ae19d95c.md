The syntax of its usage is as follows:

```
delete ptr;
```

where ptr is the pointer to memory block being released.

# EXAMPLE

```
delete ip;
```

releases the memory pointed to by the integer pointer ip.

```
delete ep;
```

releases the memory pointed to by the pointer ep of emp type.

Every usage of new operator should be matched by a delete operator.

Using the new operator, we can create arrays dynamically, i.e., we can specify the number of elements of the required type during run time and allocate the required amount of memory. The syntax of using new operator to dynamically allocate arrays is:

```
ptr = new data-type[size];
```

where ptr is a pointer to data-type and size is the number of elements of the array to be allocated. Size can be either a constant or a variable.

# EXAMPLE 1

```
int *a;
a = new int[5];
```

allocates memory for an integer array of size five and the address of the first element is assigned to the variable a.

# Program 11.19 To Allocate an Array Dynamically

```
#include <iostream.h>

int main(void)
{
    int *a, n, i;

    cout << "Enter no. of elements \n";
    cin >> n;
    a = new int[n];

    cout << "Enter" << n << "elements \n";
    for(i = 0; i < n; i++)
        cin >> a[i];
    cout << "The list of elements \n";
    for(i = 0; i < n; i++)
        cout << a[i];
    delete a; // Release the allocated memory

    return 0;
}
```