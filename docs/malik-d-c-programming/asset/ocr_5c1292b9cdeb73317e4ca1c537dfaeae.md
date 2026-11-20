```
string personType::getFirstName() const
{
    return firstName;
}

string personType::getLastName() const
{
    return lastName;
}

//constructor
personType::personType(string first, string last)
{
    firstName = first;
    lastName = last;
}
```

# EXAMPLE 10-11

In this example, we design and implement a class to manipulate an integer. Consider the integer 90237104628012645. Some of the operations that can be performed on this integer are: count the number of even digits, odd digits, and zeros; find the sum of the digits; reverse the digits; split the number in the block of three-digit numbers; and find the sum of these numbers. The following class defines some of these operations.

```
class integerManipulation
{
public:
    void setNum(long long n);
    //Function to set num.
    //Postcondition: num = n;

    long long getNum();
    //Function to return num.
    //Postcondition: The value of num is returned.

    void reverseNum();
    //Function to reverse the digits of num.
    //Postcondition: revNum is set to num with digits in
    //    the reverse order.

    void classifyDigits();
    //Function to count the even, odd, and zero digits of num.
    //Postcondition: evensCount = the number of even digits in num.
    //    oddsCount = the number of odd digits in num.
    //    zerosCount = the number of zeros in num.

    int getEvensCount();
    //Function to return the number of even digits in num.
    //Postcondition: The value of evensCount is returned.
```