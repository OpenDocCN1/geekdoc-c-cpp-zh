```
int getOddsCount();
//Function to return the number of odd digits in num.
//Postcondition: The value of oddsCount is returned.
```

```
int getZerosCount();
//Function to return the number of zeros in num.
//Postcondition: The value of zerosCount is returned.
```

```
int sumDigits();
//Function to return the sum of the digits of num.
//Postcondition: The sum of the digits is returned.
```

```
integerManipulation(long long n = 0);
//Constructor with a default parameter.
//The instance variable num is set according to the parameter,
//and other instance variables are set to zero.
//The default value of num is 0;
//Postcondition: num = n; revNum = 0; evensCount = 0;
// oddsCount = 0; zerosCount = 0;
```

```
private:
    long long num;
    long long revNum;
    int evensCount;
    int oddsCount;
    int zerosCount;
}
```

The definition of some of the member functions are:

```
void integerManipulation::setNum(long long n)
{
    num = n;
}
```

```
long long integerManipulation::getNum()
{
    return num;
}
```

```
void integerManipulation::reverseNum()
{
    cout << "See Programming Exercise 6 in Chapter 6." << endl;
}
```

```
void integerManipulation::classifyDigits()
{
    long long temp;

    temp = abs(num);

    int digit;

    while (temp != 0)
    {
        digit = temp - (temp / 10) * 10;
        temp = temp / 10;
```