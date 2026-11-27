

### TABLE 1.4 CRC Cards for the Initial Object Analysis Listed in Alphabetical Order

| 对象 | 职责 | 协作者 |
| :--- | :--- | :--- |
| Block | BlockPropertiesParameters<br>BlockIOPort<br>BlockDigWid<br>BlockAssignParameters<br>GetListOfInputPorts<br>GetListOfOutputPorts | SystemModel<br>BlockLibrary<br>Signal |
| BlockLibrary | BrowseLibraryStructure<br>DisplayDirStructure<br>DisplayDirBlocks<br>BlockDragDrop | Block<br>ModelEditor |
| ComputeEngine | Compile<br>Link<br>Simulate/Compute<br>SimultaneityDetection<br>SourceCodeGeneration | SystemModel<br>ModelEditor<br>Solver |
| Connection | GetState<br>GetFromPort<br>GetToPort<br>Update | Signal |
| ModelEditor | Palette<br>ContextMenu<br>MenuBar<br>StatusBar<br>ToolBar<br>BlockBind<br>BlockDragDrop | Block<br>SystemModel<br>BlockLibrary<br>ComputeEngine<br>Signal |
| NumericalMethod | ComputeSysState<br>ComputeTimeStepSize | ComputeEngine |
| Port | GetName<br>SetName<br>GetPosn<br>SetPosn<br>GetParameters<br>SetParameters<br>KnowsItsBlock<br>TransferSignal | Block<br>Signal |
| Signal | ConnectIOPorts<br>CreateBranchLine<br>CreateSignalLine<br>DetermineTimeStep | Block<br>Connection<br>Port<br>SystemModel<br>ModelEditor |
| Solver | SelectNumericalMethod RecordStates | SystemModel ModelEditor ComputeEngine |
| SystemModel | ModelPropertiesParameters BlockIOPortConnectivity ModelContextMenu CreateBlockSubsystem GroupBlocks | Block ModelEditor Signal |

control is expected to be used as the actual implementation to present the block groups in folders and their associated blocks as the individual tree leaves.

A CBlockShape class, contained within the CBlock class, is required to encapsulate the geometrical information of a block, e.g., its width, height, and primitive shape: an ellipse, rectangle, or triangle. The CBlock and CBlockShape classes would then be closely associated as far as setting up basic block properties is concerned.

A CConnection object is the signal flow line that connects various block ports together. Hence, the main CConnection class member variables are a reference-from port of type pointer-to-CPort, a reference to port of type pointer-to-CPort, and a signal of type pointer-to-CSignal that are propagated along the connection itself. Hence, the CConnection and CSignal classes are closely related.

The model editor facilitates the drawing of a block diagram using the GUI. In the Win32 Console Application that follows, the CModelEditor class is absent as no GUI is explored. Hence, it is envisaged that this class may not actually exist, but rather be represented by the Visual C++ MFC-based GUI-specific classes, i.e., CDocument, CMDIChildWnd, CMDIFrameWnd, CView, and CWinApp, all working together.

An input/output port, represented by the CPort class, is associated with the block upon which it resides and to which connection objects are connected. Some blocks consist of only input ports, e.g., the Output block used for graphical display, others consist of only output ports, e.g., the Constant block and function generation blocks, and the rest consist of both input and output ports, e.g., the Gain and Sum blocks. The main member variables of the CPort class are its name, position, shape, and a reference to the block to which it belongs, of type pointer-to-CBlock.

The CSignal class is used to model a signal that acts like an electrical pulse and is propagated down a wire, where the wire may be considered as the connection object. At this stage, the only member variable for the CSignal class is its name. However, other types of signals may be derived from this base CSignal class, e.g., double, matrix, and vector signals, represented by CDoubleSignal, CMatrixSignal, and CVectorSignal respectively. This class will be revisited at the system model compilation stage, when signals are propagated down a connection from one block port to another: for now, its details are sparse, and it may even be appropriate to make it very simple, allowing the signal to be the more general, matrix, data structure only.

The actual block diagram model, or system model, is represented by the CSystemModel class and, at this stage, contains a block list, a list of pointers-to-CBlock (`list<CBlock*> m_lstBlock`), and a connection list, a list of pointers-to-CConnection (`list<CConnection*> m_lstConnection`). In the ControlEng Win32 Console Application presented in Appendix A, the

### TABLE 1.5 Class Containment Relationships Organized in Five Levels

| 类 第1级 | 第2级 | 第3级 | 第4级 | 第5级 |
| :--- | :--- | :--- | :--- | :--- |
| CModelEditor | | | | |
| | CSystemModel | | | |
| | | CBlock | CBlockShape | |
| | | | CPort | |
| | | | | CBlock *p |
| | | | CSystemModel *p | |
| | | CConnection | | |
| | | | CPort | |
| | | | | CBlock *p |
| | | | CSignal | |
| CBlockLib | | | | |
| | CBlock | | | |
| | | CBlockShape | | |
| | | CPort | | |
| | | | | CBlock *p |
| | | | CSystemModel *p | |

The classes highlighted in bold are of particular interest toward generating an initial working program, elements shaded are pointers.

"system_model" object, of type CSystemModel, is the main object in the program, as it contains the lists of other entities, i.e., blocks and connections. However, in the DiagramEng Visual C++ application discussed later, the CDiagramEngDoc class, which is responsible for holding the document object and all the necessary data structures, has as a member variable, the "m_SystemModel" object of type CSystemModel. For now, CSystemModel objects can be considered to hold the whole block diagram model representing the engineering problem.

Once the main classes have been decided upon, a hierarchical structure is required to organize them in a coherent and manageable fashion to cater for extension as the project grows. Table 1.5 presents an initial class structure with five levels of containment. Two main hierarchies exist: (1) CSystemModel and (2) CBlockLib. The former involves the structure to manage all system model entities, which are used to build a block diagram representing the modeled system. The latter concerns the classification of block entities in a directory-like structure for ease of managing the available drawing entities. The "*p" notation signifies a pointer-to-Class to remind the developer that the contained class has a mechanism of referring to its parent class. Figure 1.2 is a class association tree diagram that reflects the structure in Table 1.5. Here, the left leaf of the tree emanating from CModelEditor is of particular interest toward generating an initial working program. It is interesting to note that the block library structure shown in the right branch of Figure 1.2 is actually completely ignored for now, indicating that the data structure represented by the left branch of the tree is more important. These types of organizational patterns are typical of a design procedure and indicate where attention should be focused. In Chapter 3, the class association diagram will be revisited and refined specifically for the conjoining of the Win32 Console Application, ControlEng, and the Visual C++ application, DiagramEng.

Now that an initial association structure is in place, any class inheritance (class CDerived public CBase) relationships should be listed as shown in Table 1.6: here only the CBlock, CBlockLib, and CSignal classes appear to have derived classes. The remaining classes, at least at this stage, do not appear to be parent classes from which other classes may be derived.

![](img/6111abe16905abce988c6281cdf49178_52_0.png)

### FIGURE 1.2 Initial class association relationships for block diagram model building: the left tree is of particular interest and the right tree will be considered later.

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

## 1.9 BASIC PROGRAM IMPLEMENTING THE CLASS STRUCTURE

The initial class structure appears to be satisfactory at present, but to really check whether it is sensible or not, a small test program was desired to get a better understanding of how to organize the project. At this stage, a Win32 Console Application, named ControlEng, was written to simplify organize the data structures in preparation to contain the actual model. However, later, a Visual C++ application will be required to allow the user to interact with the data structures through the MFC-provided classes introduced earlier (in alphabetical order): CDocument, CMDIChildWnd, CMDIFrameWnd, CView, and CWinApp. The ControlEng application is composed of header and source files containing the declaration and definition of classes, respectively: Table 1.7 lists the files and their contained classes.

The actual source ("filename.cpp") and header ("filename.h") files used to get an initial working Win32 Console Application are provided in alphabetical order in Appendix A (header files are shown first). The reader can port this code in an application titled, e.g., ControlEng, denoting

