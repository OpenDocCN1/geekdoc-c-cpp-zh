
```c
1  #include <stdio.h>
2
3  void cheers(void);
4
5  int main()
6  {
7      puts("Everyone gets free dinner!");
8      cheers();
9      puts("Everyone gets free dessert!");
10     cheers();
11     printf("%d\n", x);
12     puts("Everyone pays higher taxes!");
13
14     return(0);
15 }
16
17 void cheers(void)
18 {
19     int x;
20
21     for(x=0; x<3; x++)
22         printf("Huzzah! ");
23     putchar('\n');
24 }
```

Save the change and build. Don't even bother trying to run it because you won't be able to. The compiler is basically saying, “What the heck is x?” Now, try to define x and set its value inside the main function.

```c
1  #include <stdio.h>
2
3  void cheers(void);
4
5  int main()
6  {
7      int x;
8
9      x=21;
10     puts("Everyone gets free dinner!");
11     cheers();
12     puts("Everyone gets free dessert!");
13     cheers();
14     printf("%d\n", x);
15     puts("Everyone pays higher taxes!");
16
17     return(0);
18 }
19
20 void cheers(void)
21 {
22     int x;
23
24     for(x=0; x<3; x++)
25         printf("Huzzah! ");
26     putchar('\n');
27 }
28
29
```

Now save, build and run the code. The value of $x$ in the main function is unaffected by the x variable in the *cheers* function. They are considered as two different variables. Here’s another thing to remember: A function ends its run when its last statement is executed. In the *cheers* function, that’s a *putchar* at line 26.

You can bail out of a function early by using the *return* keyword. Type *return;* at line 26.

```c
1  #include <stdio.h>
2
3  void cheers(void);
4
5  int main()
6  {
7      int x;
8
9      x=21;
10     puts("Everyone gets free dinner!");
11     cheers();
12     puts("Everyone gets free dessert!");
13     cheers();
14     printf("%d\n", x);
15     puts("Everyone pays higher taxes!");
16
17     return(0);
18 }
19
20 void cheers(void)
21 {
22     int x;
23
24     for(x=0; x<3; x++)
25         printf("Huzzah! ");
26     return;
27     putchar('\n');
28 }
29
30
```

You don't need to specify a value here because the *cheers* function is a *void* function—it doesn't return anything. In the *main* function, *return* must specify a value as it does at line 17, because *main* is an *int* function. Save the changes, and then build and run the code.

The output is messy because the *putchar* statement is skipped. That code is never executed because of the *return* statement right above it. More often you'll see a function return early based on a condition, which usually involves an *if* statement or a loop. Otherwise, anywhere the *return* is found marks the spot where the function bails out, and control returns to the calling function. Or, in the case of the *main* function, control is returned back to the operating system.

A function has got to *funkt*; it is that I/O thing again. Sure, a void function is necessary and obviously valid, but most functions chew an input, and do something based on that input.

In this section, we'll talk about how functions can deal with arguments or values passed to the function. You'll see how to declare such a function, how it deals with values, and how to pass more than a single value to a function. The code below contains the *repeat* function, which accepts one argument—an integer.

```c
1  #include <stdio.h>
2
3  void repeat(int count);
4
5  int main()
6  {
7      puts("At first the raven was like:");
8      repeat(1);
9      puts("But then he was all:");
10     repeat(5);
11
12     return(0);
13 }
14
15 void repeat(int count)
16 {
17     int x;
18
19     for(x=0; x<count; x++)
20         puts("Nevermore!");
21 }
22
23
```

Within the function, the integer variable is named $count$. The function is called at lines 8 and 10, each time with a different argument. Inside the function, a local variable $x$ is declared. It is used in the $for$ statement, along with the $count$ variable. Build and run the code.

The function can also accept integer variables as arguments. Make these modifications to the code:

- In the main function, declare integer variables $a$ and $b$.
- Assign the value 1 to $a$, and 5 to $b$.
- Use a and b in the two repeat functions.

```c
1  #include <stdio.h>
2
3  void repeat(int count);
4
5  int main()
6  {
7      int a, b;
8
9      a = 1;
10     b = 5;
11
12     puts("At first the raven was like:");
13     repeat(a);
14     puts("But then he was all:");
15     repeat(b);
16
17     return(0);
18 }
19
20 void repeat(int count)
21 {
22     int x;
23
24     for(x=0; x<count; x++)
25         puts("Nevermore!");
26 }
27
28
```

Save the changes, and then build and run the code. As you can see, the output is the same. Take a look at the code below:

```c
1  #include <stdio.h>
2
3  void product(float a, float b, float c);
4
5  int main()
6  {
7      float x,y,z;
8
9      printf("Type three numbers, separated by spaces: ");
10     scanf("%f %f %f",&x,&y,&z);
11     product(x,y,z);
12
13     return(0);
14 }
15
16 void product(float a, float b, float c)
17 {
18     float p;
19
20     p = a * b * c;
21     printf("%f * %f * %f = %f\n",a,b,c,p);
22 }
23
```

In this code, you see a function that accepts three arguments. In this case, three floating-point values. The `scanf` function at line 10 reads in the three values. This is possible providing you format the input to match the format string. In the `product` function, the product of the three values is calculated and displayed. Build and run the code.

There is no limit to the number of arguments a function can accept. Although the more arguments, the more likely it will be to mess up the format. Functions don’t necessarily need to eat all the same argument type either. Take a look at the code below:

```c
1  #include <stdio.h>
2
3  void bar(char c, int count);
4
5  int main()
6  {
7      int x;
8
9      for(x=1; x<11; x++)
10         bar('*',x*2);
11
12     return(0);
13 }
14
15 void bar(char c, int count)
16 {
17     int x;
18
19     for(x=0; x<count; x++)
20         putchar(c);
21     putchar('\n');
22 }
23
24
```

The *bar* function accepts two arguments: a character and an integer value. Build and run the code. The *bar* function uses both of its arguments to output a bar of a certain character across the display.

Most functions in the C library return a value. Even when that value isn't used, it's available. Returning a value allows functions to generate output. Most of the time, that output is based on the input or arguments passed to the function. In this section, we'll explain how functions return values. They can simply generate the information, or they can manipulate arguments to produce specific output.

We'll also cover a few rules and regulations regarding functions in the C language. The code below contains a function called '*gimmeAnA*'. It's a character function returning a *char* value. The function has no input according to its prototype at line 3.

```c
1  #include <stdio.h>
2
3  char gimmeAnA(void);
4
5  int main()
6  {
7      char grade;
8
9      grade = gimmeAnA();
10     printf("On this test you received an %c.\n",grade);
11
12     return(0);
13 }
14
15 char gimmeAnA(void)
16 {
17     return('A');
18 }
19
20
```

The function is called at line 9, where its return value is assigned to the grade variable. The function itself at line 15 merely returns the single character 'A'. Build and run this code.

When a function returns a value, the value can be used immediately. You can edit the code so that the grade variable is removed. First, delete the assignment, then replace the variable in printf with the gimmeAnA function.

```c
1  #include <stdio.h>
2  char gimmeAnA(void);
3  int main()
4  {
5      printf("On this test you received a %c.\n",gimmeAnA());
6      return(0);
7  }
8
9  char gimmeAnA(void)
10 {
11     return('A');
12 }
```

Save the changes, and then build and run the code. As you can see, you still get an 'A' output. Take a look at the code below:

```c
1  #include <stdio.h>
2  float product(float a, float b, float c);
3  int main()
4  {
5      float a,x,y,z;
6      printf("Type three numbers, separated by spaces: ");
7      scanf("%f %f %f",&x,&y,&z);
8      a = product(x,y,z);
9      printf("%f * %f * %f = %f\n",x,y,z,a);
10
11     return(0);
12 }
13
14 float product(float a, float b, float c)
```
