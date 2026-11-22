```
return_type
class_name
function_name
void demo : : show_data ( )
{
cout << "cx=" << cx << "\t" << "cy=" << cy << endl;
}
```

This notation of associating a class name with function using :: is a must. It allows us to have two functions with the same name in two different classes. Then to resolve them we have to use :: operator.

# 6.2 PROGRAMMING EXAMPLES (PART-1)

```
/*PROG 6.3 DEMO OF CLASS AND OBJECT VER 3 */

#include <iostream.h>
#include <conio.h>

class demo
{
private :
int cx,cy;
public :
void input_data( );
void show_data( );
};

void demo : input_data( )
{
cout << "Enter the value of cx and cy \n";
cin >> cx >> cy;
}

void demo : show_data( )
{
cout << "cx=" << cx << "\t" << "cy=" << cy << endl;
}
```