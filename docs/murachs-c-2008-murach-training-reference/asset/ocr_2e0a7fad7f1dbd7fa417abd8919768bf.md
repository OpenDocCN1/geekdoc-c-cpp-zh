# How to return an array from a method

The code for a method that returns an array

```
private: array<double>^ GetRateArray(int elementCount)
{
    array<double>^ rates = gcnew array<double>(elementCount);
    for (int i = 0; i < rates->Length; i++)
        rates[i] = (double) (i + 1) / 100;
    return rates;
}
```

A statement that calls the method

```
array<double>^ rates = this->GetRateArray(4);
```

# How to code a method that accepts an array argument

A method that converts inches to centimeters

```
private: void ToCentimeters (array<double>^ measurements)
{
    for (int i = 0; i < measurements->Length; i++)
        measurements[i] *= 2.54;
}
```

Statements that declare the array and call the method

```
array<double>^ measurements = {1,2,3};
this->ToCentimeters(measurements);
```

# Description

+   • To return an array from a method, you code the array keyword, followed by the type of elements it contains in angle brackets and a hat symbol for the return type.

+   • To accept an array as a parameter of a method, you code the array keyword, followed by the type of elements it contains in angle brackets and a hat symbol for the parameter type. By default, arrays are passed by reference.