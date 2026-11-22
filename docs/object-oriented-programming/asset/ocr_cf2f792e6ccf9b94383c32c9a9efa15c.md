Let's discuss about the derived datatypes in the following subsections.

# Arrays

An array is a collection of data storage locations, each of which holds the same type of data. Now the question arises, why do you need this kind of complex structure to store data? There can be a situation where you need to store similar type of values for a large number of data items. Primitive datatypes are fine as long as they are used for storing single data, but what if the data to be stored are more complex? For example, suppose that you want to store the names of 50 students. You can do this by declaring 50 variables, each storing a name. However, this is not the correct approach. Imagine writing 50 statements just to store the names of the students. The solution to this problem lies in using arrays. With arrays, you can declare a single variable that is capable of storing all these 50 names. The advantage of using arrays is that they simplify programming by replacing several statements with just one or two statements. The syntax to declare an array in C++ is as follows:

```
datatype array_name [array_size];
```

In the preceding syntax,

+   - **datatype**: Refers to a legal C++ datatype
+   - **array_name**: Refers to any identifier used to identify an array
+   - **array_size**: Refers to an integer value, which represents the total number of elements an array can store

The code snippet to declare an array is as follows:

```
int item [10];
```

In the preceding code snippet, the item array of the int type is declared. This array can store a maximum of 10 elements. Let's learn about the pointer user-defined type in the next section.

# Pointer

A pointer in C++ is defined as a variable that stores the memory address of another variable. A pointer is similar to other variables in C++ and needs to be declared before it can be used. Pointers are declared in the same way as other variables. A pointer stores the address of specific datatypes, such as int, char, and float. The syntax to declare a pointer is as follows:

```
datatype *point_name;
```

In the preceding syntax,

+   - **datatype**: Refers to any legal primary C++ datatype or user-defined datatype.
+   - **point_name**: Refers to any variable name. The * informs the compiler that the variable point_name is a pointer variable.

Now, you are well-aware with the datatypes available in C++, let's discuss about the variables, which are declared using the datatypes, in the next subsection.

# Variables

A variable is an identifier used to store or represent some specific type of information within a program. In other words, a variable is a constant whose value may change in the program. A