C++

> 4.9p2
> 
> > An rvalue of an integer type or of an enumeration type can be converted to an rvalue of a floating point type. The result is exact if possible.

Who decides what is possible or if it can be represented exactly? A friendly reading suggests that the meaning is the same as C99.

# ### Common Implementations

The Unisys A Series[14,2] uses the same representation for integer and floating-point types (an integer was a single precision value whose exponent was zero).

# ### Coding Guidelines

A common, incorrect belief held by developers is that because floating numbers can represent a much larger range of values than integers and include information on fractional parts, they must be able to exactly represent the complete range of values supported by any integer type. What is overlooked is that the support for an exponent value comes at the cost of graininess in the representation for large value (if objects of integer and floating type are represented in the same number of value bits).

The major conceptual difference between integer and floating types is that one is expected to hold an exact value and the other an approximate value. If developers are aware that approximations can begin at the point an integer value is converted, then it is possible for them to take this into account in designing algorithms. Developers who assume that inaccuracies don't occur until the floating value is operated on are in for a surprise.

> **Rule 688.1**
> 
> Algorithms containing integer values that are converted to floating values shall be checked to ensure that any dependence on the accuracy of the conversion is documented and that any necessary execution-time checks against the +_DIG macros are made.

floating constant implicitly converted

The rationale behind the guideline recommendations against converting floating constants to integer constants do not apply to conversions of integer constants to floating types.

# ### Example

```
```c
#include <limits.h>
#include <stdio.h>

static float max_short = (float)SHRT_MAX;
static float max_int = (float)INT_MAX;
static float max_long = (float)LONG_MAX;

int main(void)
{
    float max_short_ml,
          max_int_ml,
          max_long_ml;

    for (int i_f=1; i_f < 3; i_f++)
    {
        max_short_ml = (float)(SHRT_MAX - i_f);
        if (max_short == max_short_ml)
            printf("float cannot represent all representable shorts\n");
        max_short=max_short_ml;
        max_int_ml = (float)(INT_MAX - i_f);
        if (max_int == max_int_ml)
            printf("float cannot represent all representable ints\n");
```
```