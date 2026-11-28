
Comment out line 10 to prove this. Save, build and run the code to see if it has any effect. Of course, the number is off because the *total* variable is not properly initialized. There’s an off chance that it may be correct because a random number could be *zero*, in which case 600 would show up.

Strings are character arrays. Normally, they are declared by using double quotes. Take a look at the code below:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     char text[] = "I am a string!";
6
7     puts(text);
8
9     return(0);
10 }
11
12
```

The character array `text` is declared at line 5. This is really simple, and is one of the best ways to declare a string or a character array. Now take a look at the code below:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     char text[] = {
6         'I', '_', 'a', 'm', '_', 'a', '_',
7         's', 't', 'r', 'i', 'n', 'g', '!', '\0'
8     };
9
10    puts(text);
11
12    return(0);
13 }
14
15
```

This code works the same as the previous exercise, but the character array is declared character-by-character, which is a phenomenal waste of time. Build and run the code. It works, but it is just too much effort.

The code does, however, point out the final character in all C language strings that must be specified: the null character. It is shown in the previous code as the escape sequence "`\0`." When you use double quotes to declare a string, the compiler automatically adds the *null* for you. But when you specify one character at a time, you must remember to add the *null*.

The *null* comes in handy when you display a string one character at a time. Take a look at the code below:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     char hello[] = "Greetings, human!\n";
6     int n;
7
8     n = 0;
9     while (hello[n] != '\0')
10    {
11        putchar(hello[n]);
12        n++;
13    }
14
15    return(0);
16 }
17
18
```

This code displays the string in the *hello* array one character at a time. The while loop marches through the string until the null character is encountered. It spits out single characters by incrementing variable $n$ as it progresses. Build and run the code.

Because the null character evaluates to the false condition in the C language, you can shorten the *while* decision to this:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     char hello[] = "Greetings, human!\n";
6     int n;
7
8     n = 0;
9     while (hello[n] )
10    {
11        putchar(hello[n]);
12        n++;
13    }
14
15    return(0);
16 }
17
18
```

Make that change to your code, and then save, build and run it. As you can see, the same output is generated, although the source code is a tad less readable to a beginning programmer. The typical array in the C language is simply a series of variables—all of the same type marching off together. But not every type of data is a single line. Sometimes you have to deal with a grid. In that case, you enter into the realm of the multi-dimensional array.

## Multi-dimensional Arrays

This section uncovers the mystery of the multi-dimensional array. You'll learn how to configure such an array and access its values. You'll also see how multi-dimensional arrays apply to strings. To visualize a multi-dimensional array, think of a grid—you have rows and columns. Take a look at the code below:

```c
1 #include <stdio.h>
2
3 #define ROWS 4
4 #define COLUMNS 4
5
6 int main()
7 {
8     int grid[ROWS] [COLUMNS];
9     int x,y;
10
11    /* initialize the array */
12    for(x=0;x<ROWS;x++)
13        for(y=0;y<COLUMNS;y++)
14            grid[x] [y] = 0;
15
16    /* display the grid */
17    for(x=0;x<ROWS;x++)
18    {
19        for(y=0;y<COLUMNS;y++)
20            printf("%d.%d: %d\t",x,y,grid[x] [y]);
21        putchar('\n');
22    }
23
24    return(0);
25 }
```

The array is declared at line 8. Two sets of square brackets are used—one for each dimension in the array. So `grid` is an integer array. It is effectively a 2 dimensional array. Lines 12 through 14 use a nested loop to fill each array element, with the value zero initializing the array.

In line 14, you see that individual array elements require two square brackets as reference. Again, think of each as rows and columns. Then, the nested loops starting at line 17 print the array in rows and columns. Build and run the code.

The output shows each array element as it would be referenced. The first one is element `0.0`. That is the first element in both directions. As a thought experiment, how would you modify the code to set the value of the third element in both dimensions to the value $1$.

We hope you remember that arrays start with element *zero*. The third element is actually referenced as `grid[2][2]`. We're going to add a line that reads `grid[2][2] = 1;`

```c
1 #include <stdio.h>
2
3 #define ROWS 4
4 #define COLUMNS 4
5
6 int main()
7 {
8     int grid[ROWS] [COLUMNS];
9     int x,y;
10
11    /* initialize the array */
12    for(x=0;x<ROWS;x++)
13        for(y=0;y<COLUMNS;y++)
14            grid[x] [y] = 0;
15
16    grid[2] [2] = 1;
17    /* display the grid */
18    for(x=0;x<ROWS;x++)
19    {
20        for(y=0;y<COLUMNS;y++)
21            printf("%d.%d: %d\t",x,y,grid[x] [y]);
22        putchar('\n');
23    }
24
25    return(0);
26 }
```

Save that change, and then build and run the code. This is how the value looks with the value 1 at grid[2][2]. You can also conjure up a two-dimensional character array, as is shown in the code below:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     char names[4][7] = {
6         "Mickey",
7         "Minnie",
8         "Goofy",
9         "Pluto",
10    };
11    int x;
12
13    for(x=0;x<4;x++)
14        printf("%s\n",names[x]);
15
16    return(0);
17 }
18
19
```

A two-dimensional character array is simply a collection of strings, but with one important caveat: The array must be dimensioned to handle the largest string. Remember, a two-dimensional array is a grid. Here, the longest string is six letters long, plus one element for the null character. That makes seven elements for each string.

When printing strings from a two-dimensional character array, you need only specify the first dimension, which is done on line 14. Build and run the code. The C language also offers three-dimensional arrays, and even more dimensions than that. When you create such an array, you need one set of brackets for each dimension. Things can get pretty complex in a hurry. For now, concentrate on playing with two-dimensional arrays.

As a thought, whether you believe it or not, if you’ve been reading this book from the beginning, you have everything you need to know to program a rudimentary Tick-Tack-Toe computer game. Give it a try.

## Chapter 12: C Language Structures

Another variable type in the C language is the structure. It is actually a combination of existing variable types all tied together into a single unit. A structure variable simply has many parts like a record in a database. This chapter presents the concept of the structure. You’ll see how to set up a structure, create structure variables, and how to access structure members.

We’ll discuss how to fill data into a structure, as well as the interesting idea of placing one structure inside another. The code below is not a complete code, of course, but shows you how a structure can be created in the C language.

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     struct record {
6         int account;
7         float balance;
8     };
9
10    return(0);
11 }
12
```

The keyword *struct* is followed by the name of the structure. In this case, the name is `record`. The structure members are contained in curly brackets; each ending with a semi-colon because the whole deal is a statement. The structure members are variable declarations. Inside this structure, you’ll find an *int* and a *float* member. The *int* member is named `account`. The *float* member is named `balance`.

By itself, the structure declaration merely creates a type of structure, like a new type of variable in the code. To use the structure, you need to declare a variable of the structure type. On line 9 we’re going to type the following:

```c
1 #include <stdio.h>
2
3 int main()
4 {
5     struct record {
6         int account;
7         float balance;
8     };
9     struct record my_bank;
10
```
