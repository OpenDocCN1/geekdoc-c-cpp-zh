```
```cpp
for (int index = 0; index < length; index++)
{
    cout << "Enter total distance traveled at time "
         << index * 10 << " units: ";
    cin >> list[index];
    cout << endl;
}
```
```

```
```cpp
void averageSpeedOverTimeInterval(double list[], int length,
                                  double avgSpeed[])
{
    for (int index = 0; index < length - 1; index++)
        avgSpeed[index] = (list[index + 1] - list[index]) / 10;
}
```
```

```
```cpp
double maxAvgSpeed(double avgSpeed[], int length)
{
    double max = avgSpeed[0];

    for (int index = 1; index < length - 1; index++)
        if (avgSpeed[index] > max)
            max = avgSpeed[index];

    return max;
}
```
```

```
```cpp
double minAvgSpeed(double avgSpeed[], int length)
{
    double min = avgSpeed[0];

    for (int index = 1; index < length - 1; index++)
        if (avgSpeed[index] < min)
            min = avgSpeed[index];

    return min;
}
```
```

```
```cpp
void print(double list[], int length, double avgSpeed[])
{
    cout << setw(7) << "Time" << setw(20) << "Distance Traveled "
         << setw(10) << "Average Speed / Time Interval" << endl;

    cout << setw(5) << 0
         << setw(14) << list[0] << setw(6) << " "
         << setw(10) << 0 << " " << [0, 0] << endl;

    for (int index = 1; index < length; index++)
    {
        cout << setw(5) << index * 10
             << setw(14) << list[index] << setw(6) << " "
             << setw(10) << avgSpeed[index - 1]
             << " [" << (index - 1) * 10 << ", "
             << index * 10 << "] " << endl;
    }
}
```
```