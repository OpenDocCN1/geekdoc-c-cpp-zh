A barrier might be required afterwards in this case to ensure that initialization is complete before any work item attempts to access the atomic variable.

+   (3) Using the clEnqueueFillBuffer function (see Section 7.5.1) after allocation and before invoking the kernel that will use the atomic variable.

Basic access to an atomic variable is provided by a set of overloaded functions, which mirror the methods of the atomic classes reported in Chapter 3. Please note that in the following signatures A refers to an atomic type and C to a compatible non-atomic type:

```
// Stores val in *var
void atomic_store(
    volatile A *var,
    C val);

// Returns the current value of *var
C atomic_load(
    volatile A *var);

// Returns the current value of *var and replaces it with val
C atomic_exchange(
    volatile A *var,
    C val);

// Compares the value of *var and if it matches *expectedV, it
// replaces it with val. Returns true if the match is successful.
// In the case of failure, it returns false and stores the value
// found in *var in *expectedV
bool atomic_compare_exchange_strong(
    volatile A *var,
    C *expected,
    C val);

// Performs the same operation as atomic_compare_exchange_strong ,
// but it may fail spuriously, i.e., it may return false even if
// *expectedV == *var
bool atomic_compare_exchange_weak(
    volatile A *var,
    C *expected,
    C val);
```

The weak variant of the compare and exchange function can offer performance benefits and/or it may suit architectures that use load-link and store-conditional (LL/SC)-based implementations. For a complete discussion on the benefits and drawbacks of the strong and weak variants, please see Section 3.8.

OpenCL also offers a set of fetch-and-modify functions as listed below: