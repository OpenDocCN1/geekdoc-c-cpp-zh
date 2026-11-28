Because the numbers array has three elements, this loop will iterate three times. The first time it iterates, the val variable will receive the value in numbers[0]. During the second iteration, val will receive the value in numbers[1]. During the third iteration, val will receive the value in numbers[2]. This code will produce the following output:

The next value is 3
The next value is 6
The next value is 9

If you wish, you can use the auto key word to specify the range variable's data type instead of specifying it yourself. Here is an example:

```
for(auto val : numbers)
{
    cout << "The next value is ";
    cout << val << endl;
}
```

Program 8-9 uses a range-based for loop to display the elements of a string array.

# Program 8-9

```
1 // This program demonstrates the range-based for loop.
2 #include <iostream>
3 #include <string>
4 using namespace std;
5
6 int main()
7 {
8    string planets[] = { "Mercury", "Venus", "Earth", "Mars",
9                         "Jupiter", "Saturn", "Uranus",
10                        "Neptune", "Pluto (a dwarf planet) };
11
12    // Display the values in the array
13    cout << "Here are the planets:\n";
14
15    for (string val : planets)
16       cout << val << endl;
17
18    return 0;
19 }
```

# Program Output

Here are the planets:
Mercury
Venus
Earth
Mars
Jupiter
Saturn
Uranus
Neptune
Pluto (a dwarf planet)