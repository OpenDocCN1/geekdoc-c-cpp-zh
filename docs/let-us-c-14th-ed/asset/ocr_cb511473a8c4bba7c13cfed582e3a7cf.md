```
struct employee e ;
strcpy ( e.name, "Shailesh" ) ;
age = 25 ;
salary = 15500.00 ;
printf ( "%s %d %f\n", e.name, age, salary ) ;
return 0 ;
}
```

```
(b) # include <stdio.h>
int main()
{
struct
{
char bookname[ 25 ] ;
float price ;
};
struct book b = { "Go Embedded!", 240.00 } ;
printf ( "%s %f\n", b.bookname, b.price ) ;
return 0 ;
}
```

```
(c) # include <stdio.h>
struct virus
{
char signature[ 25 ] ;
char status[ 20 ] ;
int size ;
} v[ 2 ] = {
"Yankee Doodle", "Deadly", 1813,
"Dark Avenger", "Killer", 1795
};
int main()
{
int i ;
for ( i = 0 ; i <= 1 ; i++ )
printf ( " %s %s\n", v.signature, v.status ) ;
return 0 ;
}
```

```
(d) # include <stdio.h>
struct s
{
```