```
operator float()
{
    float f1;
    f1 = feet + inches / 12;
    return (f1 / 3.28);
}
void display()
{
    cout << feet << "-" << inches << "\\n";
}
};
```

```
int main(void)
{
    measure m1(4, 5);
    float f1;
    cout << "\\n";
    m1.display();
    f1 = m1; // could be written as f1 = (float) m1; as well
    cout << "metres equivalent of m1 = " << f1 << "\\n";
    measure m2(5.6);
    cout << "5.6 metres in terms of feet and inches ";
    m2.display();
    return 0;
}
```

# Input-Output:

m1: 4-5
metres equivalent of m1 = 1.346545
5.6 metres in terms of feet and inches = 18-4.416

# Explanation

Program 15.13 demonstrates the conversion from float type to measure type and vice-versa. We know that one metre is equal to 3.28 feet. Given a measurement in terms of metres, conversion of the measurement into feet and inches equivalent is meaningful. As we stated earlier the conversion is accomplished with the help of the following constructor:

```
measure (float metres)
{
    float f1;
    f1 = metres * 3.28;
    feet = f1;
    inches = (f1 - feet) * 12;
}
```

The local variable f1 collects the feet equivalent of metres. The integral part of f1 is assigned to feet and the value of (f1-feet)*12 is assigned to inches. Here f1 - feet gives a fraction of a foot when