Under some rare conditions, we want only one copy of member data irrespective of the number of objects instantiated. This is accomplished with the use of the qualifier static for the member data.

Static Member Data are characterised by following properties:

+   - Only one copy of the member data is maintained irrespective of the number of objects that are created and all the objects can see it. The static member data are also called class variables.
+   - It is initialized to zero by default once the first object is instantiated. However, the default value can be changed by explicitly assigning our own value.
+   - The scope of the private static member is the class only and that of the public static member is the entire program.

# Program 13.12 To Illustrate Static Member Data

```
#include <iostream.h>
class emp
{
private:
int empno;
static int count;
public:
void get()
{
cout << "Enter empno \n";
cin >> empno;
count++;
}
void display_count()
{
cout << "Number of employees = " << count << "\n";
}
};
int emp :: count; // Initializes count to zero
int main(void)
{
emp a, b;
a.get();
b.get();
a.display_count();
b.display_count();
return 0;
}
```