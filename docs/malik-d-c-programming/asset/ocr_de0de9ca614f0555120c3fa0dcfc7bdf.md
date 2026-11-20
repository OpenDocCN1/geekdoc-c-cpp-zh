```
using namespace std;

void doDivision() throw (divisionByZero);

int main()
{
    try
    {   doDivision();    //Line 1
        //Line 2
    }   //Line 3
    catch (divisionByZero divByZeroObj)
    {   cout << "Line 4: In main: "
             << divByZeroObj.what() << endl;   //Line 4
        //Line 5
    }   return 0;    //Line 5
}

void doDivision() throw (divisionByZero)
{   int dividend, divisor, quotient;    //Line 6
    //Line 7
    try
    {   cout << "Line 8: Enter the dividend: ";   //Line 8
        cin >> dividend;    //Line 9
        cout << endl;   //Line 10

        cout << "Line 11: Enter the divisor: ";   //Line 11
        cin >> divisor; //Line 12
        cout << endl;   //Line 13

        if (divisor == 0)
        {   throw divisionByZero("Found division by 0!");   //Line 14
            //Line 15
        }   quotient = dividend / divisor;   //Line 16
        cout << "Line 17: Quotient = " << quotient   //Line 17
             << endl;   //Line 18
    }   catch (divisionByZero)
    {   throw;    //Line 19
    }   }
```

Sample Run 1: In this sample run, the user input is shaded.

Line 8: Enter the dividend: 34
Line 11: Enter the divisor: 5
Line 17: Quotient = 6