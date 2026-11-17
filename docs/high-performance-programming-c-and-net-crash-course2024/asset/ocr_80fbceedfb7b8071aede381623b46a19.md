```
bool isPrime = true;

for (int divisor = 2; divisor <= Math.Sqrt(num); divisor++)
{
    if (num % divisor == 0)
    {
        isPrime = false;
        break;
    }
}

if (isPrime)
{
    primeNumbers.Add(num);
}
```