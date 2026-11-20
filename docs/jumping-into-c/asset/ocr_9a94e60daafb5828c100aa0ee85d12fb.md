```
{
    return false;
}
}
return true;
}
}
```

Once again we translated checking a range of values into a loop. We also easily translated the if statement in our logic into an if statement in the code.

Now how do we implement isDivisible? One way is to use a special operator, called the modulus operator and represented as a % sign, that returns the remainder when dividing one number by another:17

```
10 % 2 == 0 // 10 / 2 = 5 with no remainder
```

All we need to do is check if the number has no remainder when divided by the divisor:

```
bool isDivisible (int number, int divisor)
{
    return num % divisor == 0;
}
```

Hey, and look at that! We've reduced the problem down to only things the computer understands. There aren't any more functions we need to write; everything in our program is an instruction that is either already defined, or a function that we were able to define. Let's put it all together to see the big picture.

```
#include <iostream>

// note the use of function prototypes
bool isDivisible (int number, int divisor);
bool isPrime (int number);

using namespace std;

int main ()
{
    for ( int i = 0; i < 100; i++ )
    {
        if ( isPrime( i ) )
        {
            cout << i << endl;
        }
    }
}

bool isPrime (int number)
{
    for ( int i = 2; i < number; i++)
```

17 It might seem a little bit magical that I just pulled out this new operator, but the truth is that there are other ways to check if one number is divisible by another; I just used modulus because it's the most straight-forward. If you want an exercise, try coming up with other approaches to the same problem.