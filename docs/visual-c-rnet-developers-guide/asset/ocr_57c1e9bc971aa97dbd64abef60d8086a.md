+   4. Click Save. You'll see the location entered in the Application Export Information dialog box.
+   5. Choose the Application Proxy option.
+   6. Click Next. You'll see a final COM Application Export Wizard dialog box.
+   7. Click Finish. At this point, the wizard has created the application; all you need to do is install it on the client machine.
+   8. Locate the UserADLogInstall.MSI file from the client machine. You'll need to install the proxy application on every machine.
+   9. Right-click UserADLog Install.MSI, then choose Install from the context menu. An installation dialog will appear for a few moments, then go away. At this point, you have access to the server side component through the proxy application.

If you open Component Services on the client machine at this point, you'll see that there's a new application named UserADLog. However, this application isn't the full-fledged application found on the server—it's an application proxy. Open the UserADLog Properties dialog box and you'll notice that you can't change any of the application options. This application precisely replicates the server application.

# Creating the Test Application

It's time to test the component. You'll want to create an MFC Application. Use a dialog-based application to keep things simple. The example has a name of UserADLogTest. The test application is relatively simple. All we need to do is instantiate the object, call the selected method, and view the results. The dialog box will contain two pushbuttons (IDC_MAKE_ENTRY and IDC_CLEAR_ENTRIES) to test the two methods and a text box (IDC_USER_NAME) where you can enter the username.

Create event handlers for both of the pushbuttons. Create a member variable for the text box. The example uses a name of m_UserName. You'll need to add references to the component in the source code. The first reference appears as follows in the UserADLogTestDlg.cpp file.

```
// Add support for the UserADLog component.
#include "..\\UserADLog\\UserADLog.h"
```

The second reference appears in the UserADLogTestDlg.h file. Use the following code.

```
// Include UserADLog component support.
#include "..\\UserADLog\\UserADLog_i.c"
```

Now that you have the references in place, let's look at the test code. Both buttons perform the same task. The only difference is the method they call within the component. Listing 5-2 shows the source code for OnBnClickedClearEntries().

# Listing 5-2

```
void CUserADLogTestDlg::OnBnClickedClearEntries()
{
    IADLogEntry *pLog;    // UserADLog instance.
    HRESULT    hr;        // Result of calls.
    CString    UserName;  // Active Directory user name.

    // Initialize the COM environment.
```