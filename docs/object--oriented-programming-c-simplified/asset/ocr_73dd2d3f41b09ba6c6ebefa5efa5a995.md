```
cout << E << endl;
}
};
void main()
{
    demo d;
}
OUTPUT :
Exception caught
hello from constructor
```

![](bbox=[0.253, 0.383, 0.746, 0.488])

Figure 14.10. Output screen of program 14.11

EXPLANATION : Here, we have thrown string object from the constructor. The same object is caught by the catch block.

```
/*PROG 14.12 EXCEPTION HANDLING IN CONSTRUCTOR VER 3 */
#include <iostream.h>
class demo
{
    int num;
public :
    demo(int x)
    {
        try
        {
            if(x == 0)
            throw("Zero not allowed");
            num = x;
            show ( );
        }
    }
```