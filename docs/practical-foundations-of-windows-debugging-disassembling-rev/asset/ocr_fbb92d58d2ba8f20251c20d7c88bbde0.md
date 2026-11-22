# Chapter x86.11: Function Parameters

# "FunctionParameters" Project

In this chapter, we learn how a caller function passes its parameters via stack memory and how a callee (the called function) accesses them. We will use the following project that can be downloaded from this link:

http://patterndiagnostics.com/Training/PFWDD R/x86/Chapter11/FunctionParameters.zip

Here is the project source code:

```
// FunctionParameters.cpp
int arithmetic (int a, int b);
int main(int argc, char* argv[])
{
    int result = arithmetic (1, 1);
    return 0;
}

// Arithmetic.cpp
int arithmetic (int a, int b)
{
    b = b + a;
    ++a;
    b = a * b;
    return b;
}
```