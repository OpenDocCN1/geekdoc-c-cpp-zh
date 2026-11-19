# LISTING 5.17 PrimeNumber.cpp

```
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
  const int NUMBER_OF_PRIMES = 50; // Number of primes to display
  const int NUMBER_OF_PRIMES_PER_LINE = 10; // Display 10
  int count = 0; // Count the number of prime numbers
  int number = 2; // A number to be tested for primeness

  cout << "The first 50 prime numbers are \n";

  // Repeatedly find prime numbers
  while (count < NUMBER_OF_PRIMES)
  {
    // Assume the number is prime
    bool isPrime = true; // Is the current number prime?

    // Test if number is prime
    for (int divisor = 2; divisor <= number / 2; divisor++)
    {
      if (number % divisor == 0)
      {
        // If true, the number is not prime
        isPrime = false; // Set isPrime to false
        break; // Exit the for loop
      }
    }

    // Display the prime number and increase the count
    if (isPrime)
    {
      count++; // Increase the count

      if (count % NUMBER_OF_PRIMES_PER_LINE == 0)
      {
        // Display the number and advance to the new line
        cout << setw(4) << number << endl;
      }
      else
        cout << setw(4) << number;
    }

    // Check if the next number is prime
    number++;
  }

  return 0;
}
```

| The first 50 prime numbers are |
| :--- |
| 2 3 5 7 11 13 17 19 23 29 |
| 31 37 41 43 47 53 59 61 67 71 |
| 73 79 83 89 97 101 103 107 109 113 |
| 127 131 137 139 149 151 157 163 167 173 |
| 179 181 191 193 197 199 211 223 227 229 |

![](bbox=[0.755, 0.825, 0.805, 0.865])