The above program is correct syntactically according to C++ programming language and there is no error at compile time but when we run the above program then it generates the run time error because in the above program we divide 3 by 0. When we run the above program then compiler generates the run time error “Unhandled exception in Console Application.exe: Integer division by zero.”

# Array out of Bounds (Subscript)

When we use a subscript or an index of an array that is greater than its maximum size then it generates a run time error “Array out of Bounds”. The following programming example generates an array out of bound error:

# Program # 2

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int a[] = {1, 2, 3, 4, 5};
cout<<a[6];
getch();
return 0;
}
```

In the above program the maximum size of the array is 5 and we print the value of the subscript 6 that is greater than 5 so it generates a run time error “Array out of Bounds”.

# Logical Errors

The logical errors are related to the programmer or developer programming skills or understanding and they occur when a programmer or a developer uses the incomplete or inaccurate programming codes for a particular task. The logical errors do not affect the program execution and they are not detected during the