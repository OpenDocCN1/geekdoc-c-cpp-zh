```
private void
DetectCallback(object sender, System.EventArgs e)
{
	INVOKE_CONNECT it = this.m_rapid.itReason;
	switch(it)
	{
	case INVOKE_CONNECT.START:
		this.cmdConnect.Click(this, new EventArgs()));
		this.txtStartDir.Text = @"\\";
		this.chkSubs.Checked = true;
		this.cmdFind_Click(this, new EventArgs()));
		break;
	case INVOKE_CONNECT.STOP:
		this.cmdDisconnect_Click(this, new EventArgs()));
		break;
	}
}
```

When a connection is detected, we simulate the actions a user would perform for a manual connection: Click on the Connect button, fill in the search criteria, then click on the Find button. When a disconnect event is received, we once again simulate the user action, which is to click on the Disconnect button.

# 9.4 Loading Programs and DLLs

Most of the discussion in this chapter has been about using RAPI functions to access the various parts of a device's object store. In this section, we look at starting programs running and also at loading DLLs. You can run any type of program, including Win32 programs and .NET Compact Framework programs. When it comes to loading DLLs, you can load only Win32 DLLs. The reason is that RAPI calls into DLLs at exported functions, and .NET Compact Framework libraries cannot export functions.

Of course, you can access programs and DLLs that are already present in the Windows CE file system. The really interesting scenario, however, involves downloading a program or a DLL to a device and starting it up. For that to work for Win32 executables, you must know what CPU is present on the target system. We are going to spend some time looking at how to retrieve device-side information to know what CPU is present before you download a program.

The requirements for running .NET Compact Framework programs are different. You do not need to know what CPU is present because .NET Compact Framework programs are portable between different CPUs.