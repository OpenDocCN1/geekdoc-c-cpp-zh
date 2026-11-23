# Sample Dialogue

![](bbox=[0.132, 0.175, 0.775, 0.335])

# Screen Output

```
Opening data.txt for appending.
End of appending to file.
```

The second argument ios::app is a special constant that is defined in iostream and so requires the following include directive:

```
#include <iostream>
```

Your program should also include the following, normally either at the start of the file or at the start of the function body that uses ios::app:

```
using namespace std;
```

# File Names as Input (Optional)

Thus far, we have written the literal file names for our input and output files into the code of our programs. We did this by giving the file name as the argument to a call to the function open, as in the following example:

```
in_stream.open("infile.dat");
```

This can sometimes be inconvenient. For example, the program in Display 6.2 reads numbers from the file infile.dat and outputs their sum to the file outfile.dat. If you want to perform the same calculation on the numbers in another file named infile2.dat and write the sum of these numbers to another file named outfile2.dat, then you must change the file names in the two calls to the member function open and then recompile your program. A preferable alternative is to write your program so that it asks the user to type in the names of the input and output files. This way your program can use different files each time it is run.