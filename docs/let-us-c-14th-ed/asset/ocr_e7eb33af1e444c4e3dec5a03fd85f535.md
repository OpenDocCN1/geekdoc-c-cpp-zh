```
printf( "%s %s %d\n", s, t, n );
}
```

And here is the output...

```
Let us YCYPK 101
```

Observe that in the declaration of the structure, name and author have been declared as arrays. Therefore, when we call the function display( ) using,

```
display( b1.name, b1.author, b1.callno );
```

we are passing the base addresses of the arrays name and author, but the value stored in callno. Thus, this is a mixed call—a call by reference as well as a call by value.

It can be immediately realized that to pass individual elements would become more tedious as the number of structure elements goes on increasing. A better way would be to pass the entire structure variable at a time. This method is shown in the following program:

```
# include <stdio.h>
struct book
{
 char name[ 25 ] ;
 char author[ 25 ] ;
 int callno ;
} ;
void display( struct book );

int main()
{
 struct book b1 = { "Let us C", "YPK", 101 } ;
 display( b1 ) ;
 return 0 ;
}

void display( struct book b )
{
 printf( "%s %s %d\n", b.name, b.author, b.callno ) ;
}
```