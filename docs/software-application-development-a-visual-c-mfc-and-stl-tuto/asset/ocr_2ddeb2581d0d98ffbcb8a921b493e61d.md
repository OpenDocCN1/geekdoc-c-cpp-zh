![](bbox=[0.25, 0.08, 0.75, 0.28])

FIGURE 1.2 Initial class association relationships for block diagram model building: the left tree is of particular interest and the right tree will be considered later.

| CBlock | CBlockLib | CSignal |
| :--- | :--- | :--- |
| CConstantBlock | CCtesBlockDir | CDoubleSignal |
| CDerivativeBlock | CMatlOpsBlockDir | CMatrixSignal |
| CDivideBlock | CSinkBlockDir | CVectorSignal |
| CGainBlock | CSourceBlockDir | |
| CIntegratorBlock | CSubsystemBlockDir | |
| CLinearFcnBlock | | |
| COutputBlock | | |
| CSignalGeneratorBlock | | |
| CSubsystemBlock | | |
| CSubsystemFcnBlock | | |
| CSubsystemOutBlock | | |
| CSumBlock | | |
| CTransferFcnBlock | | |

# 1.9 BASIC PROGRAM IMPLEMENTING THE CLASS STRUCTURE

The initial class structure appears to be satisfactory at present, but to really check whether it is sensible or not, a small test program was desired to get a better understanding of how to organize the project. At this stage, a Win32 Console Application, named ControlEng, was written to simplify organize the data structures in preparation to contain the actual model. However, later, a Visual C++ application will be required to allow the user to interact with the data structures through the MFC-provided classes introduced earlier (in alphabetical order): CDocument, CMDIChildWnd, CMDIFrameWnd, CView, and CWinApp. The ControlEng application is composed of header and source files containing the declaration and definition of classes, respectively: Table 1.7 lists the files and their contained classes.

The actual source ("filename.cpp") and header ("filename.h") files used to get an initial working Win32 Console Application are provided in alphabetical order in Appendix A (header files are shown first). The reader can port this code in an application titled, e.g., ControlEng, denoting