A pointer contains address. Any address is 4 byte long. So it does not matter, whose address is held in a pointer, the pointer remains 4 bytes long.

(4) At times there may be holes in a structure? Why do they exist? How can they be avoided?

In many OSs it is easier to access an entity if it placed at an address which is a multiple of 4. So while creating a structure variable in memory, each structure element is placed at an address that is a multiple of 4. This leads to creation of holes in memory. They can be avoided using a #pragma pack preprocessor directive.

(5) A recursive call should always be subjected to an if . Why? Explain with an example.

If the recursive call is not subjected to an if , the function would fall in an infinite loop.

```
void fun()
{
static int count = 0;
count++;
if (count <= 5)
{
printf("%d\n", count);
fun();
}
else
return;
}
```

[D] Attempt the following questions: [20 Marks, 5 Marks each]

(1) Define a function that receives 4 integers and returns sum, product and average of these integers.

```
include <stdio.h>
void calc (int *, int *, float *);
int main()
{
int sum, prod;
```