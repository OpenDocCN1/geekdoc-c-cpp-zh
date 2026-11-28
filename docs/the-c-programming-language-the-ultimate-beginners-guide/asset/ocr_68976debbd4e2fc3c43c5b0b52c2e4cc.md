```
18          {
19              float p;
20  
21              p = a * b * c;
22              return(p);
23          }
24  
25
```

In this code, the product function has been upgraded so that it returns the product of the values passed, which makes more sense. Build and run the code. Type three values then press Enter to view their product.

The code can be cleaned up a bit. For example, variable $p$ in the *product* function is not really needed. You can eliminate it to merely have the product returned.

```
1               #include <stdio.h>
2  
3           float product(float a, float b, float c);
4  
5           int main()
6           {
7               float a,x,y,z;
8  
9               printf("Type three numbers, separated by spaces: ");
10              scanf("%f %f %f",&x,&y,&z);
11              a = product(x,y,z);
12              printf("%f * %f * %f = %f\n",x,y,z,a);
13  
14              return(0);
15          }
16  
17          float product(float a, float b, float c)
18          {
19              return(a * b * c);
20          }
21  
22
```

Save these changes, and then build and run the code. As you can see, the result is the same. A more realistic example is shown in the code below:

```
1           #include <stdio.h>
2  
3           int max(int x, int y);
4           void isLarger(int big);
5
```