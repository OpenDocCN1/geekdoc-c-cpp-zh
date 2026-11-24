| Reason for Test | Input | Expected Output | Observed |
|---|---|---|---|
| HDL too low | 39, 99 | HDL is too low
LDL is optimal
Ratio of HDL to LDL is good | |
| HDL is okay | 59, 99 | HDL is okay
LDL is optimal
Ratio of HDL to LDL is good | |
| HDL is excellent | 69, 99 | HDL is excellent
LDL is optimal
Ratio of HDL to LDL is good | |
| LDL is optimal | 39, 99 | HDL is too low
LDL is optimal
Ratio of HDL to LDL is good | |
| LDL is near optimal | 39, 129 | HDL is too low
LDL is near optimal
Ratio of HDL to LDL is good | |
| LDL is borderline | 39, 159 | HDL is too low
LDL is borderline high
Ratio of HDL to LDL is not good | |
| LDL is high | 39, 189 | HDL is too low
LDL is high
Ratio of HDL to LDL is not good | |
| LDL is very high | 39, 195 | HDL is too low
LDL is very high
Ratio of HDL to LDL is not good | |

```
```cpp
// *****************************************************
// This program provides an environment for testing the
// EvaluateCholesterol function in isolation from program Profile.
// *****************************************************
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;
void EvaluateCholesterol(ofstream&, string);
```
```