EXPLANATION : This is very basic program which has the sole purpose to demonstrate you, how exception are thrown and caught. All exceptions which are to be thrown must be put inside the try block. Any exception thrown must precede throw keyword. The throw statement is responsible for throwing an exception. Following throw any variable of any built in data type, constants or an object of any class (built-in or user defined) or structure may be present. Any try block must have a corresponding catch block. The exception thrown by the try block is caught by the catch block. Here, we are throwing an exception “DEMO OF EXCEPTION” of char* type. So inside the catch ( ) we must have an argument of type char* which can catch the exception object thrown. Here exception thrown is caught by catch block in variable E of char* type. The catch block then executes and display the output “Exception caught = DEMO OF EXCEPTION”. After the execution of statements within catch block program continues with the statements following the catch block. If exception thrown is not handled than your program may terminate abnormally leaving all statements after try unexecuted.

# 14.4 PROGRAMMING EXAMPLES

```
/* PROG 14.2 DEMO OF EXCEPTION HANDLING, CATCHING DIVISION BY ZERO
EXCEPTION */
#include <iostream.h>
void main( )
{
    float x,y;
    cout << "Enter two numbers\n";
    cin >> x >> y;
    try
    {
        if(y!=0)
        cout << "Div= " << x/y << endl;
        else
        throw(y);
    }
    catch(float E)
    {
        cout << "Caught an Exception \n";
        cout << "y=" << y << endl;
    }
    cout << "Out of try catch block \n";
}
OUTPUT :
Enter two numbers
35 78
Div=0.448718
Out of try catch block
```