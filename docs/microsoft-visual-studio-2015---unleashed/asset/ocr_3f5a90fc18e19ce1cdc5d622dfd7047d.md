![](bbox=[0.12, 0.07, 0.88, 0.51])

FIGURE 15.10 The ColorSelector package running in Visual Studio.

# LISTING 15.4 The ColorSelectorPackage Class

Click here to view code image

```
using System;
using System.Diagnostics;
using System.Globalization;
using System.Runtime.InteropServices;
using System.ComponentModel.Design;
using Microsoft.Win32;
using Microsoft.VisualStudio;
using Microsoft.VisualStudio.Shell.Interop;
using Microsoft.VisualStudio.OLE.Interop;
using Microsoft.VisualStudio.Shell;

namespace VisualStudioUnleashed.ColorSelector
{
    /// <summary>
    /// This is the class that implements the package
    /// exposed by this
    /// assembly.
    /// The minimum requirement for a class to be
considered a valid package
```