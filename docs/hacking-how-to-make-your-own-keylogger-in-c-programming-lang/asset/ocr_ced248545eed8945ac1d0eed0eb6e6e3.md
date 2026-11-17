```
{
int a, b;
double c = 10.3, d = 60.234;

for( int i=0; i<3; i++)
{

    cout << endl << "Enter value for a or enter -1 to exit: ";
    cin >> a;
    if( a == -1 )
        break;

    cout << endl << "Enter value for b or enter -1 to exit: ";
    cin >> b;
    if( b == -1 )
        break;

    if( a > b )
    {
        cout << "A is greater than B " << i;
    }
}
```

It can be seen from the figure above,
how the for loop is written. For( int i =
0; i < 3; i++) simply means that the
variable i is assigned to hold data of
type variable and is initialized to zero.
i < 3; i++ instructs the program to run