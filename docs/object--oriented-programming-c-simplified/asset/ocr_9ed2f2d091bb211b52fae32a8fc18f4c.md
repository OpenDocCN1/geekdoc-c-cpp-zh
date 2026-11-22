We call the 2 argument constructor and set the real and imaginary part for object C1 and C2. For finding sum of C1 and C2 we call the function sum and pass C1 and C2 as argument as C3 = sum(C1, C2); In the function sum two real part and two imaginary parts are added separately and stored in a temporary array which is returned and assigned to C3. Similarly, subtraction is performed by a call to sub function and subtraction of C1 and C2 is assigned to C4. Later they are displayed by a call to show.

```
/*PROG 7.7 MULTIPLICATION & DIVISION OF TWO COMPLEX NUMBER*/
#include <iostream.h>
#include <conio.h>
class complex
{
float real;
float imag;
public :
complex( )
{
real=imag=0;
}
complex(float r, float i)
{
real = r;
imag = i;
}
void mul(complex, complex);
void div(complex,complex);
void show(char*);
};
void complex :: mul(complex A, complex B)
{
real = A.real*B.real-A.imag*B.imag;
imag = A.real*B.imag + A.imag * B.real;
}
void complex :: div(complex A, complex B)
{
double d;
d = B.real * B.real+B.imag * B.imag;
real = (A.real*B.real + A.imag*B.imag)/d;
imag = (B.real*A.imag-B.imag*A.real)/d;
}
void complex :: show(char *s)
{
```