
![](img/6111abe16905abce988c6281cdf49178_364_0.png)

FIGURE 13.2 Child frame window showing the applicable menu items, toolbars, and an empty palette.

TABLE 13.13 Context Menu Items, Intended Action, and Developmental Status

| Context | Action | Developmental Status |
|---|---|---|
| Delete Item | Deletes the selection | Works: OnDeleteItem() |
| Insert Bend Point | Inserts a bend point upon connection object | Works: OnInsertBendPoint() |
| Set Properties | Invokes a dialog window to set properties for the selection | No functionality at present |

## 13.3 TOOLBARS

The existing toolbars are (1) the Main Frame toolbar (IDR_MAINFRAME), which presents general actions that may be found under the File, Edit, and Help menus; (2) the Common Operations toolbar (IDR_TB_COMMON_OPS), which provides common operations that may be found under the existing menus (see Figure 13.3); and (3) the Common Blocks toolbar (IDR_TB_COMMON_BLOCKS), which allows the user to easily add diagram blocks to the model. The Tables 13.14 through 13.16 list the functionality that should be associated with the existing toolbar buttons; this behavior is also available from the equivalent menu entries where appropriate.

### 13.3.1 MAIN FRAME TOOLBAR

The Main Frame toolbar buttons are shown in Table 13.14: the Cut, Copy, and Paste operations have not yet been implemented and the Print operation works but requires improvement (as indicated).

![](img/6111abe16905abce988c6281cdf49178_364_1.png)

FIGURE 13.3 Three current toolbars of the DiagramEng application found directly beneath the Format menu: (1) Main Frame, (2) Common Operations, and (3) Common Blocks (top down).

TABLE 13.14 Main Frame Toolbar (IDR_MAINFRAME) Buttons, Corresponding Menu Entries, Action, and Developmental Status

| Main Frame Toolbar Button | Corresponding Menu Item | Action | Developmental Status |
|---|---|---|---|
| New | File/New | Creates a new document | Works |
| Open | File/Open | Opens an existing document | Incomplete: opens a blank document |
| Save | File/Save | Saves the active document | Incomplete: saves file but not content |
| Cut | Edit/Cut | Cuts the selection and puts it on the Clipboard | Not implemented |
| Copy | Edit/Copy | Copies the selection and puts it on the Clipboard | Not implemented |
| Paste | Edit/Paste | Inserts Clipboard contents | Not implemented |
| Print | File/Print | Prints the active document | Prints too small |
| About | Help/About | Displays program information, version number, and copyright | Works (dialog window) |

TABLE 13.15 Common Operations Toolbar (IDR_TB_COMMON_OPS) Buttons, Corresponding Menu Entries, Action, and Developmental Status

| Common Operations Toolbar Button | Corresponding Menu Item | Action | Developmental Status |
|---|---|---|---|
| Select All | Edit/Select All | Selects the entire model | Incomplete: OnEditSelectAll() |
| Add Multiple Blocks | Edit/Add Multiple Blocks | Adds multiple blocks | Works: OnEditAddMultipleBlocks() |
| Auto Fit Diagram | View/Auto Fit Diagram | Automatically fits diagram to view | Incomplete: OnViewAutoFitDiagram() |
| Build Model | Model/Build | Builds the model | Incomplete: OnModelBuild() |
| Start Simulation | Simulation/Start | Starts the simulation | Incomplete: OnSimStart() |
| Stop Simulation | Simulation/Stop | Stops the simulation | Incomplete: OnSimStop() |
| Numerical Solver | Simulation/Numerical Solver | Sets the numerical solver parameters | Incomplete: OnSimNumericalSolver() |
| Show Annotations | Format/Show Annotations | Shows diagram annotations | Incomplete: OnFormatShowAnnotations() |
| Track Multiple Items | No corresponding menu item | Selects and moves multiple items | Works: TrackMultipleItems() |

### 13.3.2 COMMON OPERATIONS TOOLBAR

The Common Operations (IDR_TB_COMMON_OPS) toolbar provides the user with a quick method to invoke operations that, in most instances, would be available through menu items. Table 13.15 indicates the toolbar button, the corresponding menu entry, the action that it performs, and the developmental status concerning its operability.

| Common Blocks Toolbar Button | Block Type | Action | Developmental Status |
|---|---|---|---|
| Derivative Block | Continuous | Inserts Derivative Block | Works |
| Integrator Block | Continuous | Inserts Integrator Block | Works |
| TransferFn Block | Continuous | Inserts TransferFn Block | Works |
| Divide Block | Math Operations | Inserts Divide Block | Works |
| Gain Block | Math Operations | Inserts Gain Block | Works |
| Sum Block | Math Operations | Inserts Sum Block | Works |
| Output Block | Sink | Inserts Output Block | Works |
| Constant Block | Source | Inserts Constant Block | Works |
| LinearFn Block | Source | Inserts LinearFn Block | Works |
| Signal Generator Block | Source | Inserts SignalGenerator Block | Works |
| Subsystem Block | Subsystem | Inserts Subsystem Block | Works |
| SubsystemIn Block | Subsystem/Source | Inserts SubsystemIn Block | Works |
| SubsystemOut Block | Subsystem/Sink | Inserts SubsystemOut Block | Works |

No menu item duplicates are available.

### 13.3.3 COMMON BLOCKS TOOLBAR

The Common Blocks toolbar (IDR_TB_COMMON_BLOCKS) buttons allow the user to efficiently add blocks to the diagram model; their actions and developmental status are listed in Table 13.16. No menu entries are provided for the block insertion operations since the use of menus is more cumbersome than buttons. Blocks may also be added using the block directory Tree View control (Figure 13.4a), which is a directory-based block listing, or a Block Library Dialog dialog window (Figure 13.4b).

## 13.4 FUNCTIONALITY TO BE ADDED

The listing of the aforementioned menu items and toolbar button-related event-handler functions clearly shows all the intended desired functionality and allows the engineer to determine the most important items that need to be further developed, in order that the software application can function in a basic form and can demonstrate the potential of the underlying concept toward possible future extension. Here, only the absolutely essential functionality is pursued to allow the user to perform model building, computation, and data serialization, where the remaining nonessential elements can be deferred until later stage, with the intent to complete all the operations listed in the previous two sections. Tables 13.17 through 13.19 list the menu items that should be developed, their actions, and the desired results of the development; here, the Child frame-based menu items, Context menu-based items, and toolbar button-based functions require initial development, where the Main frame-based entries may chain up to the Child frame-based functionality as appropriate.

### 13.4.1 CHILD FRAME-BASED MENU ITEMS

The Child frame-based menu items that are essential are listed in Table 13.17. The File menu items, Open, Close, Save, Save As, and Exit, will all be implemented in Chapter 25 toward the end of the

FIGURE 13.4 Block listing mechanisms: (a) Tree View control and (b) dialog window resource.

TABLE 13.17 Essential Development: Child Frame Menu Items, Actions, and Desired Developmental Results

| Menu Item | Action | Developmental Result |
| :--- | :--- | :--- |
| File/Open | Opens a document | Opens a previously saved document with the content present |
| File/Close | Closes a document | Closes a document prompting to save if necessary |
| File/Save | Saves the active document | Saves the content of the model to a model file |
| File/Save As | Saves the active document with a new name | Saves the content of the model to a model file with a new name |
| File/Exit | Exits the application | Exits the application prompting to save if necessary |
| Edit/Delete | Deletes the selection | Links to the existing CDiagramDoc::OnDeleteItem() function |
| Model/Build Model | Builds the active model | Builds the model |
| Simulation/Start | Starts the simulation | Starts execution of the simulation |
| Simulation/Stop | Stops the simulation | Stops execution of the simulation |
| Simulation/Numerical Solver | Sets the numerical solver parameters | Generates a dialog window with which all system numerical solver parameters may be assigned |
| Window/Close All Documents | Closes all documents | Closes all documents sequentially prompting to save if necessary |
