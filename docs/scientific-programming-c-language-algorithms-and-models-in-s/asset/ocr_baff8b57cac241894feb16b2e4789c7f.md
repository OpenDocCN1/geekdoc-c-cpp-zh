arrays of variable length. For example, it does not accept the following code:

```
int n, data[n];
printf("give the length of the data ");
scanf("%d", &n);
```

This does not necessarily produce a compilation error but it causes a fatal execution error (segmentation fault). The reason is simple: the declaration causes, among other things, the allocation of the right amount of bytes in memory to the declared array. In the previous lines of code the variable n does not have a defined value at the time of declaration. Therefore, the compiler does not know how much room to reserve for the vector data. There exist “extended” compilers accepting this syntax. Remember though that this kind of code is not portable: there is no guarantee other compilers might accept it. Instead, the code

```
int n = 3, data[n];
printf("give the length of the data ");
scanf("%d", &n);
```

is compiled and executed correctly. Indeed, the array data is assigned the length 3. Indexing beyond the third element of the array data, i.e., data[2], is possible, though, as always, causes unpredictable behavior. In none of the above cases we are allocating a variable length to the array during its declaration. Obviously, this limiting feature of the language creates problems when in our program we want to include arrays of a length which is not known beforehand. For now, the only way to solve this problem is to declare a large array with the #define directive, which we can possibly change (and re-compile) depending on our needs. However, this solution often occupies more memory than is needed; in Chapter 15 we examine some alternative solutions.

An array can be filled in various ways. Upon its declaration we can specify the number of elements and explicitly list them,

```
double x[3] = {1.2, 3.5, 2.7};
```

or simply list the elements, without specifying their total number,