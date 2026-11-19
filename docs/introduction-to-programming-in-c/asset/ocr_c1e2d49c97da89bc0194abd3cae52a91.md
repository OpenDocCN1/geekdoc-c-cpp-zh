programmed example of temperature conversion. (Note that using the exit function in the acceptTerminalInputTemp function requires the inclusion of the library cstdlib.)

```
#include <iostream>
using namespace std;
#include <cstdlib>

int acceptTerminalInputTemp ( double* );
double convertFtoC ( double ); // prototype declarations

int main () { double tempF;
cout << "Enter a Fahrenheit Temperature: ";
if ( ( acceptTerminalInputTemp ( &tempF ) )
cout << "Celsius Temperature = "
<< convertFtoC ( tempF ) << endl;

else
cout << "Invalid temperature entered." << endl;
return 0;
}

double acceptTerminalInputTemp ( double* x ) {
int status = 1; // assume valid input
double tempF;
cin >> tempF;
if ( cin.eof() )
exit (1); // terminate immediately if user entered control-z

if ( cin.good() && & tempF > -453.2 )
x = tempF;
else
{ cout << "Input value invalid or out of range" << endl;
status = 0; // return status for incorrect input
return status;
}
}

double convertFtoC ( double x )
{ return ( x - 32 ) * 5 / 9; }
```

# B.1.2 Importance of the Order of Executing Test Conditions

Another thing that is very important is the order in which tests are done. The rule is that the most important test should be done first. Both examples in the section above illustrate this rule with regard to the testing of the terminal input. In both cases, there are three