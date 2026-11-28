| Round Style | Meaning |
| :--- | :--- |
| round_toward_zero | Rounds toward zero |
| round_to_nearest | Rounds to the nearest representable value |
| round_toward_infinity | Rounds toward positive infinity |
| round_toward_neg_infinity | Rounds toward negative infinity |
| round_indeterminate | Indeterminable |

Table 5.11. Round Style of numeric_limits<>

| Denorm Style | Meaning |
| :--- | :--- |
| denorm_absent | The type does not allow denormalized values |
| denorm_present | The type allows denormalized values to the nearest representable value |
| denorm_indeterminate | Indeterminable |

Table 5.12. Denormalization Style of numeric_limits<>

guarantees that denorm_absent is 0, which is equivalent to false, whereas denorm_present is 1 and denorm_indeterminate is -1, both of which are equivalent to true. Thus, you can consider has_denorm a Boolean indication of whether the type may allow denormalized values.

# Example of Using numeric_limits<>

The following example shows possible uses of some numeric limits, such as the maximum values for certain types and determining whether char is signed:

```
// util/limits1.cpp
#include <iostream>
#include <limits>
#include <string>
using namespace std;

int main()
{
  // use textual representation for bool
  cout << boolalpha;

  // print maximum of integral types
  cout << "max(short): " << numeric_limits<short>::max() << endl;
  cout << "max(int): " << numeric_limits<int>::max() << endl;
  cout << "max(long): " << numeric_limits<long>::max() << endl;
  cout << endl;
}
```