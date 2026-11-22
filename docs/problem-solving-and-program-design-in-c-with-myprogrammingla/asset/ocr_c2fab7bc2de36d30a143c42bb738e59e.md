# FIGURE 10.20 Partial Implementation of Type and Operators for Complex Numbers

```
/*
 * Operators to process complex numbers
 */
#include <stdio.h>
#include <math.h>
/* User-defined complex number type */
typedef struct (
 double real, imag;
} complex_t;
int scan_complex(complex_t *c);
void print_complex(complex_t c);
complex_t add_complex(complex_t c1, complex_t c2);
complex_t subtract_complex(complex_t c1, complex_t c2);
complex_t multiply_complex(complex_t c1, complex_t c2);
complex_t divide_complex(complex_t c1, complex_t c2);
complex_t abs_complex(complex_t c);
/* Driver */
int
main(void)
{
 complex_t com1, com2;
/* Gets two complex numbers */
printf("Enter the real and imaginary parts of a complex number\\n");
printf("separated by a space> ");
scanf("%lf%lf", &com1);
printf("Enter a second complex number> ");
scanf("%lf%lf", &com2);
/* Forms and displays the sum */
printf("\\n");
print_complex(com1);
printf(" + ");
print_complex(com2);
printf(" = ");
print_complex(add_complex(com1, com2));

```