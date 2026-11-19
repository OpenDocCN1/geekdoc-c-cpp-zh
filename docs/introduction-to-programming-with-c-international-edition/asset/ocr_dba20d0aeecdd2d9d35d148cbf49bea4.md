# LISTING 5.17 PrimeNumber.cpp

```
1 #include <iostream>
2 #include <iomanip>
3 using namespace std;
4 
5 int main()
6 {
7    const int NUMBER_OF_PRIMES = 50; // Number of primes to display
8    const int NUMBER_OF_PRIMES_PER_LINE = 10; // Display 10
9    int count = 0; // Count the number of prime numbers
10   int number = 2; // A number to be tested for primeness
11  
12   cout << "The first 50 prime numbers are \n";
13  
14   // Repeatedly find prime numbers
15   while (count < NUMBER_OF_PRIMES)
16   {
17      // Assume the number is prime
18      bool isPrime = true; // Is the current number prime?
19  
20      // Test if number is prime
21      for (int divisor = 2; divisor <= number / 2; divisor++)
22      {
23         if (number % divisor == 0)
24         {
25            // If true, the number is not prime
26            isPrime = false; // Set isPrime to false
27            break; // Exit the for loop
28         }
29      }
30  
31      // Display the prime number and increase the count
32      if (isPrime)
33      {
34         count++; // Increase the count
35  
36         if (count % NUMBER_OF_PRIMES_PER_LINE == 0)
37         {
38            // Display the number and advance to the new line
39            cout << setw(4) << number << endl;
40         }
41         else
42            cout << setw(4) << number;
43      }
44  
45      // Check if the next number is prime
46      number++;
47   }
48  
49   return 0;
50 }
```

```
The first 50 prime numbers are
2 3 5 7 11 13 17 19 23 29
31 37 41 43 47 53 59 61 67 71
73 79 83 89 97 101 103 107 109 113
127 131 137 139 149 151 157 163 167 173
179 181 191 193 197 199 211 223 227 229
```