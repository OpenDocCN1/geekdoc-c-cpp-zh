```
printf ("in%c", ++( *( *(++argv) ) ) );
}
```

```
(4) main()
{
   int i, fun1(), fun2(), fun3();
   int (*f[3])();

   f[0] = fun1;
   f[1] = fun2;
   f[2] = fun3;
   for (i = 0; i <= 2; i++)
      (*f[i]) ();
}
fun1()
{
   printf ("nHail" );
}
fun2()
{
   printf ("nthe" );
}
fun3()
{
   printf ("nviruses!" );
}
```

```
(5) main()
{
   char huge *a = 0x00000120 ;
   char huge *b = 0x00100020 ;
   char huge *c = 0x00120000 ;

   if ( a == b )
      printf ("nHello" );
   if ( a == c )
      printf ("nHi" );
}
```

```
if ( b == c )
   printf ("nHello Hi" ) ;
if ( a > b && a > c && b > c )
   printf ("nBye" );
}
```

# [C] Answer the following:

+   (1) Can you split the following statement into two statements?
+   char far *scr = ( char far * ) 0xB8000000L ;
+   
+   (2) How would you declare an array of three function pointers
+   where each function receives two ints and returns a float?
+   
+   (3) How many bytes are occupied by near, far and huge
+   pointers?
+   
+   (4) Can two different near pointers contain two different
+   addresses but refer to the same location in memory?
+   <Yes/No>
+   
+   (5) Can two different far pointers contain two different
+   addresses but refer to the same location in memory? <Yes/No>
+   
+   (6) Why is it that for large memory models NULL has been
+   defined as 0L and for small memory models as just 0?
+   
+   (7) Can two different huge pointers contain two different
+   addresses but refer to the same location in memory?
+   <Yes/No>
+   
+   (8) In a large data model (compact, large, huge) all pointers to
+   data are 32 bits long, whereas in a small data model (tiny,
+   small, medium) all pointers are 16 bits long. <True/False>
+   
+   (9) How would you eliminate the warning generated on
+   compiling the following program?
+   main()
+   {