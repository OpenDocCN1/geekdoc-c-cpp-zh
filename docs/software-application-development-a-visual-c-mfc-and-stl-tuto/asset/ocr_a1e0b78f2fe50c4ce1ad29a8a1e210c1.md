```
```cpp
private:
    double *numerator_coeffs_vec; // vector of numerator coeffs
    double *denominator_coeffs_vec; // vector of denominator
        coeffs
};
#endif
// eof
```
```

# // Title: ControlEng.h

```
```cpp
#ifndef CONTROL_ENG_H
#define CONTROL_ENG_H // inclusion guard
// User defined consts/vars.
// User defined types
// Main line fn prototypes
int main(int argc, char **argv);
int PrepareControlEng(void);
#endif
// eof
```
```

# // Title: Signal.h

```
```cpp
#include "Block.h"
#ifndef SIGNAL_H
#define SIGNAL_H // inclusion guard
// User defined types
// Signal
class CSignal
{
public:
    CSignal(void); // creates a Signal obj. based on the datatype
    of the evolved (due to block ops.) signal
    ~CSignal(void);
// Accessor methods
    char *GetName(void);
private:
    char *signal_name; // name of the current Signal
};
// DoubleSignal
class CDoubleSignal : public CSignal
{
public:
    CDoubleSignal(void);
    ~CDoubleSignal(void);
private:
    double var; // each signal will have some numerical val
};
```
```