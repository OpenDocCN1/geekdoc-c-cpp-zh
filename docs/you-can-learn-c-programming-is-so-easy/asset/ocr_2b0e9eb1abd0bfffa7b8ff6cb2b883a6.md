procedure (myarray);
Here you have a complete example:

```
// arrays as parameters
#include <iostream>
using namespace std;
void printarray (int arg[], int length)
{
for (int n=0; n<length; n++)
cout << arg[n] << " ";
cout << "\n";
}
int main ()
{
int firstarray[] = {5, 10, 15};
int secondarray[] = {2, 4, 6, 8,
10};
printarray (firstarray,3);
printarray (secondarray,5);
return 0;
}
```

As you can see, the first parameter (int arg[]) accepts any array whose elements are of type int, whatever its
length. For that reason we have included a second parameter that tells the
function the length of each array that

5 10 15
2 4 6 8 10
58