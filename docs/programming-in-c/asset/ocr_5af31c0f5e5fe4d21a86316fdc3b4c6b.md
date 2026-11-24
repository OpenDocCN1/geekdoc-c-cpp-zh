2. Give descriptive answers with examples.

+   (a) Structures Vs arrays.
+   (b) Passing structures to functions
+   (c) Pointers to structures and functions.
+   (d) Application of malloc and calloc to structure printers
+   (e) Nested structures.

3. Deduce what the following programs do.

(a)

```
#include<stdio.h>
int main ()
{
 struct autos
 {
 char brand [5];
 float price;
 };
 int sale1, sale2,
 static struct autos auto1 = { "xyz", 50000.50 };
 static struct autos auto2 = { "abc", 50000.00 };
 if (auto2.price > auto1.price)
 printf("xyz is cheaper\n");
 else
 printf("abc is cheaper\n");
```

```
stdio.h
int main()
{
 struct autos
 {
 char brand [5];
 float price;
 };
 static struct autos auto1 = { "xyz", 50000.50 };
 static struct autos auto2 = { "abc", 50000.00 };
 if (auto2.price > auto1.price)
 printf("xyz is cheaper");
 else
 printf("abc is cheaper");
}
```

(b) Add the following after the above, before the closing brace.

```
printf("enter sales of xyz model\n");
scanf ( " %d", &sale1);
scanf ("%d enter sales of abc model\n");
scanf ("%d" , &sale2 );
autol. price = sale1 * (autol . price)
+ sale2 " autol . price );
printf ("%f\n". autol. price);
}
```