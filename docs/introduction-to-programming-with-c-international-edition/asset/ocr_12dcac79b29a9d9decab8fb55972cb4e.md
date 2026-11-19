```
void printPrimeNumbers(int numberOfPrimes)
{
   const int NUMBER_OF_PRIMES = 50; // Number of primes to display
   const int NUMBER_OF_PRIMES_PER_LINE = 10; // Display 10 per line
   int count = 0; // Count the number of prime numbers
   int number = 2; // A number to be tested for primeness

   // Repeatedly find prime numbers
   while (count < numberOfPrimes)
   {
      // Print the prime number and increase the count
      if (isPrime(number))
      {
         count++; // Increase the count

         if (count % NUMBER_OF_PRIMES_PER_LINE == 0)
         {
            // Print the number and advance to the new line
            cout << setw(4) << number << endl;
         }
         else
            cout << setw(4) << number;
      }

      // Check if the next number is prime
      number++;
   }
}

int main()
{
   cout << "The first 50 prime numbers are \\n";
   printPrimeNumbers(50);

   return 0;
}
```

| 2 | 3 | 5 | 7 | 11 | 13 | 17 | 19 | 23 | 29 |
|---|---|---|---|---|---|---|---|---|---|
| 31 | 37 | 41 | 43 | 47 | 53 | 59 | 61 | 67 | 71 |
| 73 | 79 | 83 | 89 | 97 | 101 | 103 | 107 | 109 | 113 |
| 127 | 131 | 137 | 139 | 149 | 151 | 157 | 163 | 167 | 173 |
| 179 | 181 | 191 | 193 | 197 | 199 | 211 | 223 | 227 | 229 |

We divided a large problem into two subproblems. As a result, the new program is easier to read and easier to debug. Moreover, the functions printPrimeNumbers and isPrime can be reused by other programs.

# 6.7 Overloading Functions

> Overloading functions enables you to define the functions with the same name as long as their signatures are different.

The max function that was used earlier works only with the int data type. But what if you need to determine which of two floating-point numbers has the larger value? The solution