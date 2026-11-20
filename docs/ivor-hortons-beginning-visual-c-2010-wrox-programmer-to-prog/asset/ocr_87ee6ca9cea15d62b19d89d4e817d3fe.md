| 5.25 | 53.86 | 11.40 | 3.34 | 83.39 |
| --- | --- | --- | --- | --- |
| 69.94 | 82.43 | 43.05 | 32.87 | 59.50 |
| 58.89 | 96.69 | 34.67 | 18.81 | 72.99 |
| 89.60 | 25.53 | 34.00 | 97.35 | 55.26 |
| 52.64 | 90.85 | 10.35 | 46.14 | 82.03 |
| 58.46 | 91.26 | 95.96 | 84.11 | 11.95 |
| 50.50 | 8.40 | 29.32 | 82.98 | 76.48 |
| 83.94 | 56.95 | 15.04 | 21.94 | 24.81 |

The maximum value in the array is 97.35

# How It Works

You first create an array that stores 50 values of type double:

```
array<double>^ samples = gcnew array<double>(50);
```

The array variable, samples, must be a tracking handle, because CLR arrays are created on the garbage-collected heap.

You populate the array with pseudo-random values of type double with the following statements:

```
Random^ generator = gcnew Random;
for(int i = 0 ; i < samples->Length ; i++)
    samples[i] = 100.0*generator->NextDouble();
```

The first statement creates an object of type Random on the CLR heap. A Random object has functions that will generate pseudo-random values. Here you use the NextDouble() function in the loop, which returns a random value of type double that lies between 0.0 and 1.0. By multiplying this by 100.0 you get a value between 0.0 and 100.0. The for loop stores a random value in each element of the samples array.

A Random object also has a Next() function that returns a random non-negative value of type int. If you supply an integer argument when you call the Next() function, it will return a random non-negative integer which is less than the argument value. You can also supply two integer arguments that represent the minimum and maximum values for the random integer to be returned.

The next loop outputs the contents of the array, five elements to a line:

```
Console::WriteLine(L"The array contains the following values:*);
for(int i = 0 ; i < samples->Length ; i++)
{
    Console::Write(L"{0,10:F2}*, samples[i]);
    if((i+1)%5 == 0)
        Console::WriteLine();
}
```

Within the loop, you write the value of each element with a field width of 10 and 2 decimal places. Specifying the field width ensures the values align in columns. You also write a newline character to the output whenever the expression (i+1)%5 is zero, which is after every fifth element value, so you get five to a line in the output.