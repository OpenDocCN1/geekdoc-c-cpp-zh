```
Option Strict Off
Module Module1

    Sub Main()
        Dim xlApp As Object
        Dim xlBook As Object
        Dim xlSheet As Object

        xlApp = CreateObject("Excel.Application")
        xlBook = xlApp.Workbooks.Add
        xlSheet = xlApp.Worksheets(1)
        xlSheet.Activate()
        xlSheet.Cells(1, 1) = "i*"
        xlSheet.Cells(1, 2) = "I*i"
        For i = 1 To 10
            xlSheet.Cells(i + 1, 1) = i
            xlSheet.Cells(i + 1, 2) = i * i
        Next

        xlSheet.Application.Visible = True
    End Sub

End Module
```

Code file [Module1.vb] available for download at Wrox.com

This application creates an Excel worksheet with a small table and displays it using Microsoft Excel automation objects.

The xlApp, xlBook and xlSheet variables are declared as type of Object. At build time, the compiler does not know what kind of concrete objects they will represent at run-time. For example, it does not know how exactly to execute the following assignment:

```
xlBook = xlApp.Workbooks.Add
```

This is because it does not know how to access the Workbooks operation of xlApp and the Add operation resulted from the xlApp.Workbooks operation. The compiler does not even know which kind of operations (method invocation or property access) they are.

The compiler emits code that uses the types within the Microsoft_VisualBasic_CompilerServices namespace heavily to resolve and execute those operations at run-time. When you run the application, the following actions are carried out:

+   1. The run-time recognizes that xlApp is an Excel automation object (COM object)
+   2. It asks xlApp to execute the WorkBooks operation and retrieve its result.
+   3. When the WorkBooks object is returned, the run-time asks this object to execute its Add operation.
+   4. When Add is executed, its result is stored in xlBook.