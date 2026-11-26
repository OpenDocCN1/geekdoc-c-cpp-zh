```
: value1(val1), value2(val2) ()
// Accessor functions
const T1& GetFirstValue() const
{
return value1;
}

const T2& GetSecondValue() const
{
return value2;
}
};

int main ()
{
HoldsPair<> pairIntDbl (300, 10.09);
HoldsPair<short,const char*>pairShortStr(25,"Learn templates, love
cout << "The first object contains -" << endl;
cout << "Value 1: " << pairIntDbl.GetFirstValue() << endl;
cout << "Value 2: " << pairIntDbl.GetSecondValue() << endl;

cout << "The second object contains -" << endl;
cout << "Value 1: " << pairShortStr.GetFirstValue() << endl;
cout << "Value 2: " << pairShortStr.GetSecondValue() << endl;

return 0;
}

}
```

# Output

The first object contains -
Value 1: 300
Value 2: 10.09
The second object contains -
Value 1: 25
Value 2: Learn templates, love C++

# Analysis

This simple program illustrates how to declare the template class HoldsPair to hold a pair of values of types that are dependent on the template's parameter list. Line 4 contains a template parameter list that defines two template parameters T1 and T2, with default types int and double, respectively. The accessor functions GetFirstValue() and GetSecondValue()