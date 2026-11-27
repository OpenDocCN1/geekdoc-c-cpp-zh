```
// Enable DDE Execute open
EnableShellOpen();
RegisterShellFileTypes(TRUE);
// Parse command line for standard shell commands, DDE, file open
CCommandLineInfo cmdInfo;
ParseCommandLine(cmdInfo);
// Dispatch commands specified on the command line
if (!ProcessShellCommand(cmdInfo) )
    return FALSE;
// The main window has been initialized, so show and update it.
pMainFrame->ShowWindow(m_nCmdShow);
pMainFrame->UpdateWindow();
return TRUE;
}
```

The developer will have noticed that "IDR_OUTPUTVIEW" is used as the resource ID in the creation of a new CMultiDocTemplate object. This has not yet been created, but should be the same menu resource as the IDR_MAINFRAME. Hence, copy and paste the IDR_MAINFRAME menu resource in the Menu resource folder and rename it "IDR_OUTPUTVIEW"; the menus, File, View, and Help will then be available for the Output block view.

# 20.2.4 Add a COutputBlockView Class to Support Drawing within Its View

The developer will have also noticed that in the CDiagramEngApp::InitInstance() function the final argument in the "new CMultiDocTemplate()" statement to create a pointer-to-CDocTemplate is "RUNTIME_CLASS(COutputBlockView)". This involves a new COutputBlockView class.

+   1. Hence, add a new MFC-type class to the project named, COutputBlockView, with base class CView.
+   2. Augment the class declaration with the code shown in bold in the following so that it is of a similar structure to the existing CDiagramEngView class (also derived from CView).
+   3. Add the inline definition of the GetDocument() function to the "OutputBlockView.h" header file beneath the class declaration as shown in bold in the following.
+   4. Since the definition of the GetDocument() function in the "OutputBlockView.h" header file returns a pointer-to-CDocument, the header file, "DiagramEngDoc.h", needs to be included at the top of the "OutputBlockView.h", also shown in bold.

```
#if !defined(AFX_OUTPUTBLOCKVIEW_H__251D1F63_48DA_42CF_A8C2_
D74F721B8C88__INCLUDED_)
#define AFX_OUTPUTBLOCKVIEW_H__251D1F63_48DA_42CF_A8C2_D74F721B8C88__
INCLUDED_

#if _MSC_VER > 1000
#pragma once
#endif // _MSC_VER > 1000
// OutputBlockView.h : header file
//

#include "DiagramEngDoc.h" // rqd. since GetDocument() fn returns a
CDiagramEngDoc-ptr
```