time. Every other time you need to access the component, you call upon the services of the managed component instead.

If you do decide to move an application or component completely over to .NET, it's important to realize that none of the old code will work. All that you can move is your business logic. This means that you need to rewrite every entry and every display routine and might even need to reformat the business logic to fit within the confines of .NET.

Sometimes you'll run into a problem where the .NET Framework doesn't provide an equivalent to a Windows API call. For example, you can't Call DirectX using the .NET Framework (at least not in the current version). In this case, you'll need to retain the current calls in your code. However, you'll need to reformat them as Platform Invocation (P/Invoke) calls. A P/Invoke call relies on the DllImport attribute to gain access to a Windows API or other external function call. Here's a simple example of a P/Invoke call at work:
#include "stdafx.h"

```
#using <mscorlib.dll>

#using <system.dll>

#include <tchar.h>

// Make sure you include the InteropServices namespace.
using namespace System;
using namespace System::Runtime::InteropServices;

// Import the MessageBeep function so we can use it.
[DllImport("User32", EntryPoint = "MessageBeep")]
bool MessageBeep(int uType);

// This is the entry point for this application
int _tmain(void)
{
    // Play the default beep.
    MessageBeep(-1);

    return 0;
}
```

If you compile and run this code, you'll hear the standard beep. However, the important consideration is that you now have access to the **MessageBeep()** API call found in User32. The same technique works well for other API calls as well.

Visual C++ users can salvage a few items from their old applications. For example, the Version and String resources work fine under the new version of Visual C++. You can also use icons, cursors, HTML, and bitmaps from older applications. Dialog layouts will import into Visual C++ .NET, but you can't use them within the managed environment (see Listing 12-1 for details on how .NET works with dialog boxes). Likewise, you'll need to create new menus and accelerators for your applications. None of these items import into a .NET application particularly well.