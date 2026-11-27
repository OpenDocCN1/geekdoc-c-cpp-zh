![](bbox=[0.26, 0.085, 0.735, 0.285])

FIGURE D.13 Debug Assertion Failed message concerning memory on the heap.

The developer can prevent the leak by setting "_m_Delete = 1", in which case no memory leaks are present or reported.

If the developer sets "_m_Delete = 2" to experiment with the erroneous double deletion of memory and runs the code with the debugger, then the Debug Assertion Failed error message presented in the dialog window (Figure D.13) indicates a problem with memory on the heap.

If the developer clicks Retry to debug the DebugEx application, the following screen is presented (Figure D.14a), and the Call Stack window shows the flow of control that led to the crash. In particular, the function CDataExDlg::OnBtndexDlgBtnMemory() calls operator delete, and

![](bbox=[0.11, 0.475, 0.895, 0.845])

FIGURE D.14 (a) The line of code showing the assertion failure after the user clicks Retry on the Microsoft Visual C++ Debug Library dialog box (Figure D.13).