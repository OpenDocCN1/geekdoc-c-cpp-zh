```
6: {
7:     float fahrenheit;
8:     float celsius;
9:
10:    std::cout << "Please enter the temperature in Fahrenheit: ";
11:    std::cin >> fahrenheit;
12:    celsius = convert(fahrenheit);
13:    std::cout << "Here's the temperature in Celsius: ";
14:    std::cout << celsius << "\n";
15:    return 0;
16: }
17:
18: // function to convert Fahrenheit to Celsius
19: float convert(float fahrenheit)
20: {
21:     float celsius;
22:     celsius = ((fahrenheit - 32) * 5) / 9;
23:     return celsius;
24: }
```

Here's output produced by running the program three times with the user input Fahrenheit values 212, 32, and 85:

Please enter the temperature in Fahrenheit: 212
Here's the temperature in Celsius: 100

Please enter the temperature in Fahrenheit: 32
Here's the temperature in Celsius: 0

Please enter the temperature in Fahrenheit: 85
Here's the temperature in Celsius: 29.4444

This program has a convert() function defined in lines 19–24 that takes one argument: a float value called fahrenheit.

A local variable named celsius is declared in line 21 and assigned a value in line 22. The value is determined using the three-step formula for converting Fahrenheit to Celsius:

+   - Subtract 32 from the number.
+   - Multiply the result by 5.
+   - Divide that result by 9.

The converted value is returned by the function in line 23. When the function ends, the local variables fahrenheit and celsius cease to exist and no longer can be used.

In the main() method, a variable named fahrenheit is created to hold the value input by user. A variable named celsius holds the converted version of that temperature. These variables have the same names as the local variables in the convert() function, but they are different variables.