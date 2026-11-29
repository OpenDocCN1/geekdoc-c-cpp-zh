```
```c
return ( &product );
}
```
```

```
```c
(7)
main()
{
char *c = 4000 ;
int *i = 4000 ;
long *l = 4000 ;
float *f = 4000 ;
double *d = 4000 ;
printf ( "\nc = %u, c + 1 = %u", c, c + 1 ) ;
printf ( "\ni = %u, i + 1 = %u", i, i + 1 ) ;
printf ( "\nl = %u, l + 1 = %u", l, l + 1 ) ;
printf ( "\nf = %u, f + 1 = %u", f, f + 1 ) ;
printf ( "\nd = %u, d + 1 = %u", d, d + 1 ) ;
}
```
```

```
```c
(8)
main()
{
int i = 10, j = 20, diff ;
diff = &j - &i ;
printf ( "\naddress of i = %u address of j = %u", &i, &j ) ;
printf ( "\ndifference of addresses of i and j is %d", diff ) ;
}
```
```

```
```c
(9)
main()
{
int *i, *j ;
j = i * 2 ;
printf ( "\nj = %u", j ) ;
}
```
```

```
```c
(10)
main()
{
int i = 10 ;
printf ( "\nvalue of i = %d address of i = %u", i, &i ) ;
}
```
```

```
```c
&i = 7200 ;
printf ( "\nnew value of i = %d new address of i = %u", i, &i ) ;
}
```
```

```
```c
(11)
float a = 3.14 ;
float **z ;
float **y ;
float ***x ;
float ****w ;
float *****v ;
float ******w ;
float ** fun1 ( float * ) ;
float ***** fun2 ( float *** ) ;
main()
{
clrscr() ;
z = fun1 ( &a ) ;
printf ( "%u %f", z, *z ) ;
}
float ** fun1 ( float *z )
{
y = &z ;
v = fun2 ( &y ) ;
return ( *v ) ;
}
float ***** fun2 ( float **x )
{
w = &x ;
return ( w ) ;
}
```
```

# [B] State True or False: