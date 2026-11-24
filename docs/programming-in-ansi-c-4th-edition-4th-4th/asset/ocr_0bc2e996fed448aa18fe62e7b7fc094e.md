Memory addresses within a computer are referred to as pointer constants. We cannot change them; we can only use them to store data values. They are like house numbers. We cannot save the value of a memory address directly. We can only obtain the value through the variable stored there using the address operator (&). The value thus obtained is known as pointer value. The pointer value (i.e. the address of a variable) may change from one run of program to another. Once we have a pointer value, it can be stored into another variable. The variable that contains a pointer value is called a pointer variable.

# 11.3 ACCESSING THE ADDRESS OF A VARIABLE

The actual location of a variable in the memory is system dependent and therefore, the address of a variable is not known to us immediately. How can we then determine the address of a variable? This can be done with the help of the operator & available in C. We have already seen the use of this address operator in the scanf function. The operator & immediately preceding a variable returns the address of the variable associated with it. For example, the statement

```
p = &quantity;
```

would assign the address 5000 (the location of quantity) to the variable p. The & operator can be remembered as 'address of'.

The & operator can be used only with a simple variable or an array element. The following are illegal use of address operator:

+   1. &125 (pointing at constants).
+   2. int x[10];
+   3. &x (pointing at array names).
+   4. &(x+y) (pointing at expressions).

If x is an array, then expressions such as &x[0] and &x[i+3] are valid and represent the addresses of 0th and (i+3)th elements of x.

# Example 11.11 Write a program to print the address of a variable along with its value.

The program shown in Fig. 11.4, declares and initializes four variables and then prints out these values with their respective storage locations. Note that we have used %u format for printing address values. Memory addresses are unsigned integers.

```
Program
main()
{
 charf 'a';
 int x;
```

```
float p, q;
a = 'A';
x = 125;
p = 10.25, q = 18.76;
printf("%c is stored at addr %u\n", a, &a);
printf("%d is stored at addr %u\n", x, &x);
printf("%f is stored at addr %u\n", p, &p);
printf("%f is stored at addr %u\n", q, &q);
```

# Output

A is stored at addr 4436.
125 is stored at addr 4434.
10.250000 is stored at addr 4442.
18.760000 is stored at addr 4438.

# Fig. 11.4 Accessing the address of a variable

# 11.4 DECLARING POINTER VARIABLES

In C, every variable must be declared for its type. Since pointer variables contain addresses that belong to a separate data type, they must be declared as pointers before we use them. The declaration of a pointer variable takes the following form:

```
data_type *pt_name;
```

This tells the compiler three things about the variable pt_name.

+   1. The asterisk (*) tells that the variable pt_name is a pointer variable.
+   2. pt_name needs a memory location.
+   3. pt_name points to a variable of type data_type.

For example,
int *p; /* integer pointer */
declares the variable p as a pointer variable that points to an integer data type. Remember that the type int refers to the data type of the variable being pointed to by p and not the type of the value of the pointer.

```
float *p; /* float pointer */
```

declares x as a pointer to a floating-point variable.

The declarations cause the compiler to allocate memory locations for the pointer variables p and x. Since the memory locations have not been assigned any values, these locations may contain some unknown values in them and therefore they point to unknown locations as shown: