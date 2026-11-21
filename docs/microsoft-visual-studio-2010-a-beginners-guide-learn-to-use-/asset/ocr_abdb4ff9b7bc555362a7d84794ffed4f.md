![](bbox=[0.11, 0.1, 0.95, 0.46])

# Figure 12-9 The Macro editor

# Listing 12-3 Code for the ValidateStringParameter macro

```
C#:
Option Strict OFF
Option Explicit OFF
Imports System
Imports EnvDTE
Imports EnvDTE80
Imports EnvDTE90
Imports EnvDTE90a
Imports EnvDTE100
Imports System.Diagnostics

Public Module RecordingModule

Sub ValidateStringParameter()
    DTE.ActiveDocument.Selection.WordLeft()
    DTE.ActiveDocument.Selection.WordRight(True)
    DTE.ActiveDocument.Selection.Copy()
    DTE.ExecuteCommand("Edit.Find")
```