# ## TRY IT OUT Using Debug and Trace

This example is an exercise for some of the trace and debug functions I have described. Create a CLR console project and modify it to the following:

![](bbox=[0.04, 0.19, 0.08, 0.24])

```
// Ex11_03.cpp : main project file.
// CLR trace and debug output

#include "stdafx.h"

using namespace System;
using namespace System::Diagnostics;

public ref class TraceTest
{
public:
    TraceTest(int n):value(n) {}

    property TraceLevel Level
    {
        void set(TraceLevel level) {sw->Level = level; }
        TraceLevel get(){return sw->Level; }
    }

    void FunA()
    {
        ++value;
        Trace::Indent();
        Trace::WriteLine(L"Starting FunA");
        if(sw->TraceInfo)
            Debug::WriteLine(L"FunA working...");
        FunB();
        Trace::WriteLine(L"Ending FunA");
        Trace::Unindent();
    }

    void FunB()
    {
        Trace::Indent();
        Trace::WriteLine(L"Starting FunB");
        if(sw->TraceWarning)
            Debug::WriteLine(L"FunB warning...");
        FunC();
        Trace::WriteLine(L"Ending FunB");
        Trace::Unindent();
    }

    void FunC()
    {
        Trace::Indent();
        Trace::WriteLine(L"Starting FunC");
        if(sw->TraceError)
```