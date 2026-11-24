```
int i;
for(i=0;i<a;i++)

sum=sum+x[i]; /* find sum of all the numbers */ avg=sum/a; /* find average */
return avg;
}
```

# **Self Assessment Questions**

+   1.In C, an array subscript starts from __________
+   2.An array name is a pointer. (True/False)
+   
+   3.Will there be a compilation error for the following program segment?(Yes/No)

```
int a[5] = {1, 2, 3, 4, 5};
int b[5] = {5, 4, 3, 2, 1};
int c[5][5];
...
c=a+b;
...
```

# **7.3 Multidimensional Arrays**

The C language allows arrays of any dimension to be defined. In this section, we will take a look at two-dimensional arrays. One of the most natural applications for a two-dimensional array arises in the case of a matrix. In C, the two-dimensional matrix can be declared as follows: