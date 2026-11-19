```
return 0;
}
```

In the example program execution below, the user entered a five-character string as shown, and on the following line of output, the program listed the two forms of the values for all ten elements. The first five displays are from the user's input string. The sixth display is the null-terminator character, for which only the digit 0 is shown. The displays of the remaining four elements show the original garbage that was left in the uninitialized array by the compiler when it created the program's executable file.

```
Enter input string > zxcvb
*z 122*x 120*c 99*v 118*b 98* 0* |-52* |-52* |-52* |-52
```

The second example, which follows, uses the new operator to obtain ten bytes of dynamic space on the running program's Heap. Then, the call to cin.getline() allows the user to enter a string of up to ten characters into that Heap space and prints out the contents of that space, as in the above example.

```
#include <iostream>
using namespace std;
int main ( ) {
    int i;
    char * b;
    if (b = new (char[10]))
    {
        cout << "Enter input string > ";
        cin.getline(b, 10);
        if(!cin.eof())
        for (i = 0; i < 10; +++i)
        {cout << "'" << *(b+i) << "' " << (int) *(b+i);
        if (((i+1)%10)) cout << endl;}
        cout << endl;
    }
    return 0;
}
```