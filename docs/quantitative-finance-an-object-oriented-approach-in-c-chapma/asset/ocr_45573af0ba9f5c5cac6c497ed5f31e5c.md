```
#include <iostream>
#include "Matrix.h"

using namespace std;

int main(int argc, char *argv[])
{
	int i,j;
	Matrix A(3,4),B(3,4);
	// assign values to matrix elements
	for (i=0;i<3;i++)
		for (j=0;j<4;j++)
			A(i,j) = 0.1*i+j;
	B(i,j) = 1.0 - A(i,j);
	cout << "Matrix A:\n" << A;
	cout << "Matrix B:\n" << B;
	return EXIT_SUCCESS;
}
```

Listing 2.5: Writing matrices to cout

![](bbox=[0.22, 0.49, 0.78, 0.67])

Figure 2.1 Running MatrixOut.exe from a command line window

2.1, the contents of the Matrix is displayed in the window. However if the output is redirected into a file, as in

```
MatrixOut > Matrix.csv
```

then the contents of the Matrix is written to the file Matrix.csv rather than the display. This is typically sufficient for creating test output during the development phase of a project.

7 Once the code has been sufficiently tested, it can be integrated into a more user-friendly environment, e.g. as an XLL for use from Microsoft Excel — see Appendix A.