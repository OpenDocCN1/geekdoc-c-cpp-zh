# Declaring a One-Dimensional Array

The first step to start working with an array is to declare an array. In Java, an array is declared in the same way as a data variable is declared. The syntax to declare a one-dimensional array is:

```
data_type var_name [ ];
```

In the preceding syntax:

+   - `data_type` is the datatype of an array, which specifies the type of elements that will be stored in an array.

+   - `var_name` is name of the array.

Another syntax to declare a one-dimensional array is:

```
data_type [ ] var_name;
```

The following code snippet shows the declaration of the arrays named roll_no and tele_no of datatype int:

```
int roll_no [];
int [] tele_no;
```

Both arrays given in preceding code snippet are declared correctly according to the Java syntaxes. Declaring an array does not mean to create an array. To create an array, memory must be allocated to it. Until memory is not allocated to an array, the `null` value is assigned to the declared array.

Let's create a one-dimensional array in the next section.

# Creating a One-Dimensional Array

Once you have declared a one-dimensional array, the next step is to actually create that array by allocating memory to it. The new operator is used to allocate memory to an array. The syntax to create a one-dimensional array is as follows:

```
var_name = new data_type [ size ];
```

In the preceding syntax:

+   - `var_name` is the name of the array declared in the preceding section

+   - `new` is the operator, which is used to allocate memory to `var_name`.

+   - `data_type` is the datatype of the elements that will be stored in the array.

+   - `size` is the total number of elements that will be stored in the array.

Total memory that will be allocated to an array depends on the data_type of the array elements and the size of the array. The following example creates an array of size 10:

```
roll_no = new int [10];
```

According to the preceding example, the total number of the elements that roll_no array can store are 10. The total amount of the memory allocated to roll_no array is 40 bytes. The array, roll_no is allocated 40 bytes because total numbers of elements are 10 and elements have datatype int. An element of type int takes 4 bytes, therefore, 4 * 10 = 40.