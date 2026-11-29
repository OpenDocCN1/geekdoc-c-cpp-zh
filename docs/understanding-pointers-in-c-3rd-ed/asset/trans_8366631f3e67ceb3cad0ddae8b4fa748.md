

这在下面的程序中显示。函数 fun1( ) 将基址作为指向整数的指针返回，函数 fun2( ) 将其作为指向第 0 个一维数组的指针返回，而函数 fun3( ) 将其作为指向整数二维数组的指针返回。请仔细注意函数的原型声明。

```c
/* Program 28 */
/* Three ways of returning a 2-D array from a function */
#define ROW 3
#define COL 4
main( )
{
    int i, j ;
    int *a ;
    int ( *fun1( ) ) ;
    int ( *b )[COL] ;
    int ( *fun2( ) )[COL] ;
    int *p ;
    int ( *c )[ROW][COL] ;
    int ( *fun3( ) )[ROW][COL] ;
    clrscr( ) ;
    a = fun1( ) ;
    printf ( "\nArray a [ ][ ] in main( ):\n" ) ;
    for ( i = 0 ; i < ROW ; i++ )
    {
        for ( j = 0 ; j < COL ; j++ )
            printf ( "%d ", * ( a + i * COL + j ) ) ;
    }
    printf ( "\n" ) ;
    getch( ) ;

    b = fun2( ) ;

    printf ( "\nArray b [ ][ ] in main( ):\n" ) ;
    for ( i = 0 ; i < ROW ; i++ )
    {
        p = b + i ;
        for ( j = 0 ; j < COL ; j++ )
        {
            printf ( "%d ", *p ) ;
            p++ ;
        }

        printf ( "\n" ) ;
    }
    getch( ) ;
    c = fun3( ) ;

    printf ( "\nArray of [ ][ ] in main( ):\n" ) ;
    for ( i = 0 ; i < ROW ; i++ )
    {
        for ( j = 0 ; j < COL ; j++ )
            printf ( "%d ", ( *c )[ i ][ j ] ) ;
    }
    printf ( "\n" ) ;
    getch( ) ;
}

int *fun1( )
{
    static int a[ROW][COL] = {
        1, 2, 3, 4,
        5, 6, 7, 8,
        9, 0, 1, 6
    };
    int i, j ;

    printf ( "\nArray a[][] in fun1():\n" ) ;
    for ( i = 0 ; i < ROW ; i++ )
    {
        for ( j = 0 ; j < COL ; j++ )
            printf ( "%d ", a[i][j] ) ;
        printf ( "\n" ) ;
    }
    return ( int * ) a ;
}

int ( *fun2( ) )[COL]
{
    static int b[ROW][COL] = {
        9, 4, 6, 4,
        1, 3, 2, 1,
        7, 5, 1, 6
    };
    int i, j ;
    printf ( "\nArray b[][] in fun2():\n" );
    for ( i = 0 ; i < ROW ; i++ )
    {
        for ( j = 0 ; j < COL ; j++ )
            printf ( "%d ", b[i][j] );
        printf ( "\n" );
    }
    return b ;
}

int ( *fun3( ) )[ROW][COL]
{
    static int c[ROW][COL] = {
        6, 3, 9, 1,
        2, 1, 5, 7,
        4, 1, 1, 6
    };
    int i, j ;
    printf ( "\nArray c[][] in fun3():\n" );
    for ( i = 0 ; i < ROW ; i++ )
    {
        for ( j = 0 ; j < COL ; j++ )
            printf ( "%d ", c[i][j] );
        printf ( "\n" );
    }
    return ( int ( * )[ROW][COL] ) c ;
}
```

fun1() 中的数组 a[][]：
1 2 3 4
5 6 7 8
9 0 1 6

main() 中的数组 a[][]：
1 2 3 4
5 6 7 8
9 0 1 6

fun2() 中的数组 b[][]：
9 4 6 4
1 3 2 1
7 5 1 6

main() 中的数组 b[][]：
9 4 6 4
1 3 2 1
7 5 1 6

fun3() 中的数组 c[][]：
6 3 9 1
2 1 5 7
4 1 1 6

main() 中的数组 c[][]：
6 3 9 1
2 1 5 7
4 1 1 6

## 从函数返回 3-D 数组

如果你已经理解了如何从函数返回二维数组，那么同样可以从函数返回三维数组。这样做的四种可能方式是将基址作为：

- 指向整数的指针
- 指向第 0 个一维数组的指针
- 指向第 0 个二维数组的指针
- 指向三维数组的指针

下面给出的程序实现了返回三维数组的这四种方式。

```c
/* Program 29 */
/* Four ways of returning a 3-D array from a function */
#define SET 2
#define ROW 3
#define COL 4
main()
{
    int i, j, k;
    int *a;
    int *fun1();
    int (*b)[COL];
    int (*fun2())[COL];
    int (*c)[ROW][COL];
    int (*fun3())[ROW][COL];
    int *p;
    int (*d)[SET][ROW][COL];
    int (*fun4())[SET][ROW][COL];
    clrscr();
    a = fun1();
    printf( "\nArray a[][][] in main():\n" );
    for ( i = 0 ; i < SET ; i++ )
    {
        for ( j = 0 ; j < ROW ; j++ )
        {
            for ( k = 0 ; k < COL ; k++ )
                printf( "%d ", *( a + i * ROW * COL + j * COL + k ) );
            printf( "\n" );
        }
        printf( "\n" );
    }
    getch();
    b = fun2();
    printf( "\nArray b[][][] in main():\n" );
    for ( i = 0 ; i < SET ; i++ )
    {
        p = ( int * ) ( b + i * ROW );
        for ( j = 0 ; j < ROW ; j++ )
        {
            for ( k = 0 ; k < COL ; k++ )
            {
                printf( "%d ", *p );
                p++;
            }
        }
        printf( "\n" );
    }
    printf( "\n" );
    getch() ;
    c = fun3() ;

    printf ( "\nArray c[][][] in main():\n" );
    for (i = 0; i < SET; i++)
    {
        p = (int *) (c + i);
        for (j = 0; j < ROW; j++)
        {
            for (k = 0; k < COL; k++)
            {
                printf ( "%d", *p );
                p++;
            }
        }
        printf ( "\n" );
    }
    printf ( "\n" );
    getch() ;
    d = fun4() ;

    printf ( "\nArray d[][][] in main():\n" );
    for (i = 0; i < SET; i++)
    {
        for (j = 0; j < ROW; j++)
        {
            for (k = 0; k < COL; k++)
                printf ( "%d", (*d)[i][j][k] );
            printf ( "\n" );
        }
        printf ( "\n" );
    }
    getch() ;
}

int * fun1()
{
    int i, j, k;
    static int a[SET][ROW][COL] =
    {
        { 1, 2, 3, 4,
          5, 6, 7, 8,
          9, 3, 2, 1
        },
        { 2, 3, 5, 7,
          4, 3, 9, 2,
          1, 6, 3, 6
        }
    };

    printf ( "\nArray a[][][] in fun1():\n" );
    for (i = 0; i < SET; i++)
    {
        for (j = 0; j < ROW; j++)
        {
            for (k = 0; k < COL; k++)
                printf ( "%d", a[i][j][k] );
            printf ( "\n" );
        }
    }
    printf ( "\n" );
    return ( int * ) a ;
}

int ( *fun2( ) )[COL]
{
    int i, j, k ;
    static int b[SET][ROW][COL] = {
        9, 4, 6, 4,
        1, 3, 2, 1,
        7, 5, 2, 1,
        6, 3, 9, 1,
        2, 1, 5, 7,
        4, 1, 1, 6
    };
    printf ( "\nArray b[][][] in fun2( ):\n" );
    for ( i = 0 ; i < SET ; i++ )
    {
        for ( j = 0 ; j < ROW ; j++ )
        {
            for ( k = 0 ; k < COL ; k++ )
                printf ( "%d ", b[ i ][ j ][ k ] ) ;
            printf ( "\n" ) ;
        }
        printf ( "\n" ) ;
    }
    printf ( "\n" );
    return ( int (*)[COL] ) b ;
}

int ( *fun3( ) )[ROW][COL]
{
    int i, j, k ;
    static int c[SET][ROW][COL] = {
        9, 4, 6, 4,
        1, 3, 2, 1,
        7, 5, 1, 6
    },
    {
        6, 3, 9, 1,
        2, 1, 5, 7,
        4, 1, 1, 6
    };
    printf ( "\nArray c[][][] in fun3( ):\n" );
    for ( i = 0 ; i < SET ; i++ )
    {
        for ( j = 0 ; j < ROW ; j++ )
        {
            for ( k = 0 ; k < COL ; k++ )
                printf ( "%d ", c[ i ][ j ][ k ] ) ;
            printf ( "\n" ) ;
        }
        printf ( "\n" ) ;
    }
    return ( int (*)[ROW][COL] ) c ;
}

int ( *fun4( ) )[SET][ROW][COL]
{
    int i, j, k ;
    static int d[SET][ROW][COL] = {
        3, 1, 8, 5,
        9, 6, 5, 2,
        2, 0, 1, 6
    },
    {
        7, 3, 2, 7,
        1, 4, 2, 3,
        9, 1, 0, 6
    };
    printf ( "\nArray d[][][] in fun4():\n" ) ;
    for ( i = 0 ; i < SET ; ++i )
    {
        for ( j = 0 ; j < ROW ; ++j )
        {
            for ( k = 0 ; k < COL ; k++ )
                printf ( "%d", d[i][j][k] ) ;
        }
        printf ( "\n" ) ;
    }
    printf ( "\n" ) ;
    return ( int (*)[SET][ROW][COL] ) d ;
}
```

fun1() 中的数组 a[][][]：
1 2 3 4
5 6 7 8
9 3 2 1
2 3 5 7
4 3 9 2
1 6 3 6

main() 中的数组 a[][][]：
1 2 3 4
5 6 7 8
9 3 2 1
2 3 5 7
4 3 9 2
1 6 3 6

fun2() 中的数组 b[][][]：
9 4 6 4
1 3 2 1
7 5 2 1
6 3 9 1
2 1 5 7
4 1 1 6

main() 中的数组 b[][][]：
9 4 6 4
1 3 2 1
7 5 2 1
6 3 9 1
2 1 5 7
4 1 1 6

fun3() 中的数组 c[][][]：
9 4 6 4
1 3 2 1
7 5 1 6
6 3 9 1
2 1 5 7
4 1 1 6

main() 中的数组 c[][][]：
3 1 8 5
9 6 5 2
2 0 1 6
7 3 2 7
1 4 2 3
9 1 0 6

fun4() 中的数组 d[][][]：
1 7 0 5
2 3 9 1
5 1 1 6

main() 中的数组 d[][][]：
1 7 0 5
2 3 9 1
5 1 1 6

## 指针数组

就像可以有 int 数组或 float 数组一样，也可以有指针数组。由于指针变量始终包含一个地址，指针数组只不过是一组地址的集合。指针数组中存在的地址可以是独立变量的地址、数组元素的地址或任何其他地址。适用于普通数组的所有规则，同样完全适用于指针数组。我认为一个程序将阐明这一概念。

```c
/* Program 30 */
main()
{
    int *arr[4] ; /* array of integer pointers */
    int i = 31, j = 5, k = 19, l = 71, m ;
    arr[0] = &i ;
    arr[1] = &j ;
    arr[2] = &k ;
    arr[3] = &l ;
    for ( m = 0 ; m <= 3 ; m++ )
        printf ( "\n%d", * ( arr[m] ) ) ;
}
```

以下是输出...

- 31
- 5
- 19
- 71
- 0

![](img/6577173eed0a4e69b21775a979fdd704_44_0.png)

图 2.8

