# Exercises

# [A] What will be the output of the following programs?

```
```c
# include <stdio.h>
int main()
{
    enum status { pass, fail, atkt } ;
    enum status stud1, stud2, stud3 ;
    stud1 = pass ;
    stud2 = fail ;
    stud3 = atkt ;
    printf( "%d %d %d\n", stud1, stud2, stud3 ) ;
    return 0 ;
}
```
```

```
```c
# include <stdio.h>
int main()
{
    printf( "%f\n", ( float ) ( ( int ) 3.5 / 2 ) ) ;
    printf( "%d\n", ( int ) ( ( float ) 3 / 2 ) * 3 ) ) ;
    return 0 ;
}
```
```

# [B] Point out the error, if any, in the following programs:

```
```c
# include <stdio.h>
int main()
{
    typedef struct patient
    {
        char name[ 20 ] ; int age ;
        int systolic_bp ; int diastolic_bp ;
    } ptt ;
    ptt p1 = { "anil", 23, 110, 220 } ;
    printf( "%s %d\n", p1.name, p1.age ) ;
    printf( "%d %d\n", p1.systolic_bp, p1.diastolic_bp ) ;
    return 0 ;
}
```
```

```
```c
# include <stdio.h>
void show() ;
int main()
```
```