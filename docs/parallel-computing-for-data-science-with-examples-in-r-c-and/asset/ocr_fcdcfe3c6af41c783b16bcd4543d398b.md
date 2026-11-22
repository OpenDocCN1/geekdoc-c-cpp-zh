```
int main() {
// allocate space for an array y of 10
// integers, and a single integer i
int y[10], i;
for (i = 0; i < 5; i++)
// input y[i]
scanf("%d",&y[i]);
sqrt(y,10); // call the function
for (i = 0; i < 5; i++)
printf("%d\n",y[i]);
}
```

Here is the compilation and sample run, using the gcc compiler:

```
$ gcc -g Learn.c
$ ./a.out
5 12 13 8 88
25
144
169
64
7744
```

# C.0.2 Analysis

The comments explain most points, but a couple need detailed elaboration. First, consider line 20. Every C program (or other executable binary program, for that matter) is required to have a main() function, where execution will start.

As you see in line 23 and other places, every variable needs to be declared, meaning that we must request the compiler to make space for it. Since array indices start at 0 in C, this means we have to set up y[0] through y[9]. The compiler also needs to know the type of the variable, in this case integer.

The scanf() function has two arguments, the first here being the character string "%d", which defines the format. Here we are specifying to read in one integer ('d' refers to "decimal number").

Things get more subtle in the second argument, where we see a major philosophical difference between C and R. The latter prides itself in (usually) not allowing side effects, meaning that in R one cannot change the value of