# Example 6.4: A Sample Function That Is Difficult to Test Completely

```
float f(int bool, float x, struct f_type *p)
{
    int i,j, count;
    float temp;

    count = 0;
    for (i = 0; i < 10; i = i + 1)
    {
        if (bool == 0)   /* false */
            do_something (bool);
        else
            count = do_something_else (bool, x);
    }
    for(i = 0; i < 10; i = i + 1)
        for(j = 0; j < 20; j = j + 1)
        {
            switch (i + j)
            {
                case 0 :
                    do_something (bool);
                    break;
                case 1:
                    do_something_else(bool, x);
                    break;
                default:
                    do_something_different (p);
            } /* end switch */
        } /* end for loop */
-------------------------------------------------------------------------------- other code here --------------------------------------------------------------------------------
switch (count)
{
    case-1:
        printf ("error\n");
        exit (1);
    case 0:
        printf ("Count = 0\n");
        return (0);
    default:
        temp = x*x;
        return temp;
}
```