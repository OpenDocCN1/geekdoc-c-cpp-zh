```
```cpp
class demo
{
    public :
    static void show()
    {
        cout << "Demo of static function\n";
    }
};
void main()
{
    clrscr();
    demo :: show();
    getch();
}
OUTPUT :
Demo of static function
```
```

EXPLANATION : As mentioned earlier a static function which is one for all objects and which is called by using :: with class name. In the program we have defined a static function show which is called in the main using class name as demo :: show ().

```
```cpp
/*PROG 6.46 DEMO OF STATIC FUNCTION VER 2*/
#include < iostream.h>
#include < conio.h>
class demo
{
    public :
    static void show ()
    {
        cout << "Demo of static function \n";
    }
};
void main ()
{
    clrscr ();
    demo d1;
    demo :: show ();
    d1.show ();
    getch ();
}
```
```