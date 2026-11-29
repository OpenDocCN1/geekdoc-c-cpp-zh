
- 3. Set the project type to Dialog Based and click Next

- 4. Remove the check box of the About Box. Set the Title to MFC Extension Library then click Finish and click OK

- 5. Design the dialog box as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_716_0.png)

| Control | ID | Caption | Additional Properties |
| :--- | :--- | :--- | :--- |
| Static Text | | Number 1: | |
| Static Control | IDC_NUMBER1 | | Align Text: Right |
| Static Text | | Number 2: | |
| Edit Control | IDC_NUMBER2 | | Align Text: Right |
| Button | IDC_CALCULATE | Calculate | Default Button: True |
| Static Text | | Result: | |
| Edit Control | IDC_RESULT | | Align Text: Right |
| Button | IDCANCEL | Close |

- 6. Press Ctrl + W to access the ClassWizard. In the Member Variables tab, Add a Variable for each edit box as follows:

![](img/8d750926e7c1e0d6ded8725292a4384d_716_1.png)

- 7. Using Windows Explorer or My Computer, copy the MFCExt.lib and the mfcextent.h files from the folder of the previously created library and paste them in the folder of the current project (the lib and the h files are in different folder but you should paste them in the main folder of the current project)

- 8. To include the library in the current project, on the main menu, click Project -> Add To Project -> Files ...

- 9. Change the Files of Type to Library Files (.lib). Select the MFCExt.lib file and click OK

- 10. Display the dialog box. Double-click the Calculate button. Accept the suggested name of the function and click OK

- 11. Implement the event as follows:

```cpp
// MFCExTestDlg.cpp : implementation file
//

#include "stdafx.h"
#include "MFCExTestDlg.h"
#include "MFCExTestDlg.h"

#include "mfcxtent.h"

#ifdef _DEBUG
#define new DEBUG_NEW
#undef THIS_FILE
static char THIS_FILE[] = __FILE__;
#endif

/////////////////////////////////////////////////////////////////////////////
// CMFCExTestDlg dialog

CMFCExTestDlg::CMFCExTestDlg(CWnd* pParent /*=NULL*/)
	: CDialog(CMFCExTestDlg::IDD, pParent)
{
	//{{AFX_DATA_INIT(CMFCExTestDlg)
	m_Number1 = _T("0.00");
	m_Number2 = _T("0.00");
	m_Result = _T("0.00");
	//}}AFX_DATA_INIT
	m_hIcon = AfxGetApp()->LoadIcon(IDR_MAINFRAME);
}

...

void CMFCExTestDlg::OnCalculateBtn()
{
	// TODO: Add your control notification handler code here
	double Number1, Number2, Result;

	UpdateData();

	// Evaluate the content of each operand edit box
	if (MFCExtensions::IsNumeric(m_Number1) == TRUE )
	{
		Number1 = MFCExtensions::StringToFloat(m_Number1);
	}
	else
	{
		AfxMessageBox("Invalid Number");
		Number1 = 0.00;
	}

	if (MFCExtensions::IsNumeric(m_Number2) == TRUE )
	{
		Number2 = MFCExtensions::StringToFloat(m_Number2);
	}
	else
	{
		AfxMessageBox("Invalid Number");
		Number2 = 0.00;
	}
	Result = Number1 + Number2;
	m_Result.Format("% .2f", Result);
	UpdateData(FALSE);
}
```

- 12. Test the application

![](img/8d750926e7c1e0d6ded8725292a4384d_718_0.png)

## 22.4 Win32 DLL

### 22.4.1 Introduction

A Win32 DLL is a library that can be made available to programs that run on a Microsoft Windows computer. As a normal library, it is made of functions and/or other resources grouped in a file. The DLL abbreviation stands for Dynamic Link Library. This means that, as opposed to a static library, a DLL allows the programmer to decide on when and how other applications will be linked to this type of library. For example, a DLL allows different applications to use its library as they see fit and as necessary. In fact, applications created on different programming environments can use functions or resources stored in one particular DLL. For this reason, an application dynamically links to the library.

You create a DLL like any other application, as a project. This project must contain at least one file. From your experience, you probably know that each C++ program contains the main() function and each Win32 application contains a WinMain() function. These are referred to as entry-points because the compiler always looks for these functions as the starting point of an application. In the same way, a Win32 DLL must contain an entry point function. The most regularly used function as the entry point is called DllMain. Unlike a C++ program that uses main() and unlike a Win32 application that uses WinMain(), a DLL can have a different function as the entry-point but it must have an entry point. When building your DLL, you will need to communicate your entry-point to the compiler.

When creating the DLL, you must provide a way for external applications to access the functions or resources included in the DLL. There are two main ways you will do this: using a statement that indicates that a particular function will be exported, or by creating an additional specially configured file that will accompany the DLL.

### 22.4.2 Fundamentals of a DLL

We have mentioned that a DLL is created as a project that contains at least one source file and this source file should present an entry-point. After creating the DLL, you will build and distribute it so other programs can use it. When building it, you must create a library file that will accompany the DLL. This library file will be used by other programs to import what is available in the DLL:

![](img/8d750926e7c1e0d6ded8725292a4384d_719_0.png)

When the import library is created, it contains information about where each available function is included in the DLL, and can locate it. When an application needs to use a function contained in the DLL, it presents its request to the import library. The import library checks the DLL for that function. If the function exists, the client program can use it. If it does not, the library communicates this to the application and the application presents an error.

Normally, the import library is created when building the DLL but you must provide a mechanism for the compiler to create it. There are two main ways you do this. You can use a calling convention that allows the compiler to detect what function will be accessible to the clients of the DLL. In this case, each one of these functions will start with the `__declspec` modifier. When creating the DLL, the `__declspec` modifier must take as argument the `dllexport` keyword.

The functions do not have to be included in the main file that contains the entry-point; it may simply be convenient to do it that way.

### Practical Learning: Creating a DLL

- 1. To start a new project, on the main menu, click File -> Project...

- 2. In the New Project dialog box, in the Project Type list, select Visual C++. In the Templates list, click Win32 Project

- 3. In the Name edit box, type MomentOfInertia

![](img/8d750926e7c1e0d6ded8725292a4384d_720_0.png)

- 4. Click OK

- 5. In the Win32 Application Wizard, in the left frame, click Application Settings. In the Application Type section, click the DLL radio button

![](img/8d750926e7c1e0d6ded8725292a4384d_720_1.png)

- 6. Click Finish

- 7. Change the contents of the MomentOfInertia.cpp file as follows:

```cpp
// MomentOfInertia.cpp : Defines the entry point for the DLL application.
//

#include "stdafx.h"

// Calculation of the moment of inertia
// Rectangle
extern "C" __declspec(dllexport)double MOIRectangle(double b, double h);
// Semi-Circle
extern "C" __declspec(dllexport)double MOISemiCircle(double r);
// Triangle
extern "C" __declspec(dllexport)double MOITriangle(double b, double h, int);

BOOL APIENTRY DllMain( HANDLE hModule,
                       DWORD  ul_reason_for_call,
                       LPVOID lpReserved
)
{
return TRUE;
}
double MOIRectangle(double b, double h)
{
return b * h * h / 3;
}
double MOISemiCircle(double r)
{
const double PI = 3.14159;
return r * r * r * r * PI / 8;
}
double MOITriangle(double b, double h, int)
{
return b * h * h / 12;
}
```

- 8. To create the DLL, on the main menu, click Build -> Build MomentOfInertia

- 9. Open Windows Explorer and open the Debug folder of the current project. Notice that a file with dll extension and another file with lib extension have been created

### 22.4.3 Win32 DLL Test

Naturally you should test your DLL to make sure it behaves as expected, before distributing it to other applications. For an application to be able to use the DLL, it must be able to locate its dll and its lib files. The simplest way to do this is to simply copy and paste these files in the client project. Some other times, the DLL and its library will need to reside in the system directory. To make the DLL available to an application, you must import the DLL into the application. Although there are various ways to do this, the simplest consists of adding it to the project by using the main menu where you would click Project -> Add Existing Item..., and selecting the lib file.

We mentioned that, when creating the DLL, you should use the __declspec(dllexport) modifier for each function that will be accessed outside of the DLL. In the project that is using the DLL, each function that will be accessed must be declared using the __declspec(dllimport) modifier.

### Practical Learning: Testing a DLL

- 1. To start a new project, display the New Project dialog box

- 2. In the Project Types, click Visual C++ Projects. In the Templates, click MFC Application

- 3. In the Name edit box, type MOITest and press Enter

- 4. In the MFC Application Wizard, create the application as Dialog Based without an About Box and set the Dialog Title to Moment Of Inertia DLL Test

- 5. Click Finish
