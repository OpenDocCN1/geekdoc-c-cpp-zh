```
3 void product(float a, float b, float c);
4
5 int main()
6 {
7	a	float x,y,z;
8
9		printf("Type three numbers, separated by spaces: ");
10		scanf("%f %f %f",&x,&y,&z);
11		product(x,y,z);
12
13		return(0);
14 }
15
16 void product(float a, float b, float c)
17 {
18	a	float p;
19
20	a	p = a * b * c;
21	a	printf("%f * %f *%f = %f\n",a,b,c,p);
22	a}
23
```

In this code, you see a function that accepts three arguments. In this case, three floating-point values. The `scanf` function at line 10 reads in the three values. This is possible providing you format the input to match the format string. In the `product` function, the product of the three values is calculated and displayed. Build and run the code.

There is no limit to the number of arguments a function can accept. Although the more arguments, the more likely it will be to mess up the format. Functions don’t necessarily need to eat all the same argument type either. Take a look at the code below:

```
1 #include <stdio.h>
2
3 void bar(char c, int count);
4
5 int main()
6 {
7	int x;
8
9	for(x=1;x<11;x++)
10		bar('*',x*2);
11
12	return(0);
13 }
```