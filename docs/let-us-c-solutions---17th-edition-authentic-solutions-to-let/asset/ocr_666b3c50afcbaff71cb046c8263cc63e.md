```
{
unsigned char a;
unsigned int num;
printf ("nEnter a number:");
scanf ("%hu", &num);
num = num & 0x0OFF;
a = num;
showbits (num);
printf ("\n");
if ((a & _BV(3)) == _BV(3))
printf ("Its third bit is on\n");
else
printf ("Its third bit is off\n");
if ((a & _BV(6)) == _BV(6))
printf ("Its sixth bit is on\n");
else
printf ("Its sixth bit is off\n");
if ((a & _BV(7)) == _BV(7))
printf ("Its seventh bit is on\n");
else
printf ("Its seventh bit is off\n");
return 0;
}
void showbits (unsigned char n)
{
int i;
```