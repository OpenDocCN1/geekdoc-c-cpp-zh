```
int s, int* mc, float* kr);
void super(float** x, float** cr, int** sa, int** sb, int* ta, int* tb,
int** rc, float alfa, unsigned int mm, unsigned int m, unsigned int n,
unsigned int n, unsigned int ntb, unsigned int l, unsigned int ok, unsigned
int skon,
int* mc, int* s, int* k1, int* k2, float* kr,
unsigned int uptntr, unsigned int updip, unsigned int upsah,
unsigned int updmn, unsigned int uper, unsigned int tn, unsigned int sizei,
FILE* vivod);
```

```
/* ============================================================ */
/* * main function. */
/* * Calling other functions ... */
/* * Output is done as HTML */
```

```
void main()
{
char model[65];
unsigned int mm, mc, nc, ok, op, skon, f, mm, mk, mrm;
float delta, alfa;
unsigned int uptntr, upepar, upid, uptkor;
unsigned int uptntr, updip, upsah, updmn, uper, upech;
float
**xx, **yy; /* float xx [um+1][un+1], yy [un+1] */
int
i, j;
unsigned int tn, nsm;
float
a, b, c, c1, c2;
float
ymin, ymax; ymid, xmin, xmax, xmid, razmax;
float
ri, ri1, r0, r5;
unsigned int ch, sizef;
char
ch;
FILE
*vvod;
FILE
*vivod;
if((vvod=fopen("inok.dat", "r"))==NULL)
{
puts("File inok.dat is not found!");
puts("Sample input data (file inok.dat):");
puts("");");
puts("Agricultural dataset: He et al.");
puts(" 12 0 1 2 2");
puts(" 12 20 5 20");
puts("0.0 0.0 1.0");
puts("1 1 1 1 1");
puts("1 1 0 0");
puts("1 1");
puts("0.707 0.385 0.707 0.385 1 1");
puts("0.600 0.437 0.600 0.437 2 2");
puts("0.700 0.505 0.693 0.505 3 3");
puts("0.717 0.343 0.717 0.343 4 4");
puts("0.688 0.605 0.688 0.605 5 5");
puts("0.533 0.380 0.533 0.380 6 6");
```