the argument is also passed in this function.

```
[ void display(struct book b)]
```

We know that the value in b has arrived, now we will write printf() to print it. [ printf("\n %d %s %f", b.bookid, b.title, b.price);

This display function is also ready.

“scanf () does not take data from direct keyboard. The keyboard's data first goes to the input buffer. scanf () takes data from the input buffer. First, the scanf() goes into the buffer. If scanf() finds the empty buffer then it calls a function and then provide inputs the data from keyboard. If scanf() finds buffer full, he will not give permission to take new data from the keyboard. gets() work of is also to take data from the input buffer.

# Processing:-

“First of all scanf () is running, it get full buffer and when gets() is running then it get also buffer full. So in this way it is not able to take the fresh input data from the keyboard. So the data which is already placed in the buffer, went into the title of gets(). Then the price data went away in scanf().The solution to this problem is that when the get () runs, it should get the buffer empty. So for this, we have to write something before the gets() function.

+   - fflush(stdin);

It is an identifier, so it has to be included in the header file first. So for this we will write in the starting of the program. (#include<stdio.h>)

# Full Program-

```
#include<stdio.h>
struct book
{
int bookid;
char title[20];
float price;
};
struct book input()
{
struct book b
printf("Enter bookid, title and price");
sanf("%d", &b.bookid);
fflush(stdin);
gets(b.title);
scanf("%f", &b.price);
return(b);
```