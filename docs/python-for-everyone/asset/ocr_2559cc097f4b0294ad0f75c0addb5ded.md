The following example program reads values from standard input, multiplies them by 10, and prints the result in reverse order. The program uses three functions:

+   - The readFloats function returns a list, using the algorithm of Section 6.3.1.
+   - The multiply function has a list argument. It modifies the list elements.
+   - The printReversed function also has a list argument, but it does not modify the list elements.

# ch06/reverse.py

```
1 ##
2 # This program reads, scales and reverses a sequence of numbers.
3 #
4 #
5 def main() :
6    numbers = readFloats(5)
7    multiply(numbers, 10)
8    printReversed(numbers)
9 #
10 # Reads a sequence of floating-point numbers.
11 # @param numberOfInputs the number of inputs to read
12 # @return a list containing the input values
13 #
14 def readFloats(numberOfInputs) :
15    print("Enter", numberOfInputs, "numbers:")
16    inputs = []
17    for i in range(numberOfInputs) :
18       value = float(input(""))
19       inputs.append(value)
20    return inputs
21 #
22 # Multiplies all elements of a list by a factor.
23 # @param values a list of numbers
24 # @param factor the value with which element is multiplied
25 #
26 def multiply(values, factor) :
27    for i in range(len(values)) :
28       values[i] = values[i] * factor
29 #
30 # Prints a list in reverse order.
31 # @param values a list of numbers
32 #
33 def printReversed(values) :
34    # Traverse the list in reverse order, starting with the last element
35    i = len(values) - 1
36    while i >= 0 :
37       print(values[i], end = " ")
38       i = i - 1
39    print()
40 #
41 # Start the program.
42 main()
```

# Program Run

```
Enter 5 numbers:
12
```