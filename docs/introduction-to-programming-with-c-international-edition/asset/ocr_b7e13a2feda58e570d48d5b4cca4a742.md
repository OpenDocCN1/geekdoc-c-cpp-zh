```
{
    input >> number; // Read data
    cout << number << " "; // Display data
    sum += number;
}

    input.close();

    cout << "\\nSum is " << sum << endl;

    return 0;
}
```

```
95 56 34
Total score is 185
Done
```

The program reads data in a loop (lines 12–17). Each iteration of the loop reads one number. The loop terminates when the input reaches the end of file. When there is nothing more to read, eof() returns true. For this program to work correctly, there shouldn’t be any blank characters after the last number in the file. In Chapter 13, we will discuss how to improve the program for handling the unusual cases for blank characters after the last number in the file.

# 5.1 Analyze the following code. Is count < 100 always true, always false, or sometimes true or sometimes false at Point A, Point B, and Point C?

```
int count = 0;
while (count < 100)
{
    // Point A
    cout << "Welcome to C++!\\n";
    count++;
    // Point B
}
// Point C
```

# 5.2 What is wrong if guess is initialized to 0 in line 14 in Listing 5.3?

# 5.3 How many times are the following loop bodies repeated? What is the printout of each loop?

```
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i << endl;
```

```
int i = 1;
while (i < 10)
if (i % 2 == 0)
cout << i++ << endl;
```

```
int i = 1;
while (i < 10)
if (i++ % 2 == 0)
cout << i << endl;
```