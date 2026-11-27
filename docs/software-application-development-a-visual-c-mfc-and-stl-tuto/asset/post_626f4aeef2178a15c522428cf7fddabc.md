
and unsnapped to and from block input and output ports, respectively, where the tail point can also emanate from another connection's bend point. Finally, the deletion of individual connection-based bend points and whole connection objects is implemented.

### Chapter 7, Automatic Block Placement
Addresses placement of blocks on the palette by comparing two possible methods. Blocks are automatically placed in an array-like manner, horizontally and vertically, in the earliest available position on the palette, such that they are sufficiently spaced apart.

### Chapter 8, Connection-Based Bend Points
Explores the implementation of functionality concerning a primary connection's bend points to which other, secondary connections may be attached and remain connected. The deletion of bend points, to which other connections are attached, requires the disconnection of secondary connection tail points prior to primary connection-based bend point deletion. The automatic connection of connection end points to ports and bend points allows the user to simultaneously draw connection and link diagram entities together. In addition, the deletion of a block invokes automatic disconnection of any connected objects from the block ports.

### Chapter 9, Block Dialog Windows
Adds block-based dialog windows to the project that may be used to enter block-specific parameters by double-left-clicking the block. To add dialog window-based functionality for each block type, six key steps are pursued: (1) insertion of a dialog window resource and all necessary controls, (2) creation of a class for the dialog window, (3) attachment of variables to the dialog window controls, (4) the addition of functionality to the dialog window buttons, (5) the addition of functionality to initialize the class variables, and (6) the addition of an overriding block dialog window parameter input function to each derived block class that creates an instance of the appropriate block dialog window.

### Chapter 10, Conversion of String Input to Double Data
Details all the steps required to transform CString user input, entered through a block's parameter-input dialog window, to double member data. The steps involve stripping a string of unwanted leading and trailing characters, determining the number of rows and columns of input data, and conversion of the string into a matrix or vector. The Constant, Gain, Integrator and Transfer Function blocks all require string processing.

### Chapter 11, Moving Multiple Items
Introduces the simultaneous movement of multiple diagram entities, including blocks and connection objects, through the use of a CRectTracker object and a rectangular rubber-band tracking region. The user can circumscribe the items, followed by left-clicking within the region and subsequently drag the entities to another location on the palette.

### Chapter 12, Addition of a Tree View Control
Discusses the addition of a Tree View control for the display of a block directory tree, the leaves of which may be double-clicked to add blocks to a system model. The key steps involve adding a dialog resource, attaching a class to the dialog, attaching a variable to the dialog window control to be used to display Tree View items, performing of initialization, and the adding of icons for the Tree View leaves. Finally, the docking of the Tree dialog window to the Main frame is performed manually according to a nine-step procedure, since the CTreeDialog class is inherited from the CDialog base class rather than the CDialogBar class.

### Chapter 13, A Review of Menu and Toolbar-Based Functionality—Part 1
Reviews the existing menu and toolbar-based functionality to determine the necessary features to be added and involve (1) the Main frame-based and Child frame-based menus and (2) the Main frame, Common Blocks, and Common Operations toolbars.

### Chapter 14, Context Menu Extension
Pursues the extension of the Context menu to allow the user to easily delete multiple grouped items using a CRectTracker object and to set and numerical solver properties through a Set Properties entry that invokes the corresponding entity-specific dialog window and updates user input to the appropriate class.

### Chapter 15, Setting Port Properties
Introduces a port properties dialog window to allow the user to specifically configure block input and output ports via an entry on the Context menu. The number of input ports for the Sum and Divide blocks may be adjusted via their corresponding block dialog parameter input windows. The drawing of block ports, depending on their connection status, and the drawing of port signs, is also added. Finally, the mechanism to delete a port via an entry on the Context menu is implemented.

### Chapter 16, Key-Based Item Movement
Provides instructions for adding functionality for the keyboard-based, fine-scale movement of blocks and connection-based bend points to the project. An entry is added to the Context menu whose event-handler function sets a flag-like member variable used to control four possible movement-related states: no movement, recording of the address of the diagram entity to be moved, moving a block, and moving a bend point.

### Chapter 17, Reversing Block Direction
Presents a method to reverse the orientation of a block and its ports, such that diagrams can be drawn in a more flexible manner with connections, denoting the path of signal flow, being able to be drawn entering a block in both the forward and reverse directions: this allows the correct drawing of feedback loops.

## PART II: MODEL COMPUTATION AND DATA

### Chapter 18, Model Validation
Discusses the process of validating a model in preparation for model computation and checks the following: (1) the existence of at least one source block and one output block in the model, (2) the connection status of block ports, and (3) the connectivity of model connections to block input and output ports. Errors detected at the model validation stage are presented flashing in red, and this is done through the usage of a device context and the setting of its attributes at the stage of drawing the system model. Finally, functionality is added to prevent the user from connecting more than one head or tail point to an input or output port.

### Chapter 19, Non-Feedback-Based Signal Propagation
Clarifies the difference between direct signal propagation, used for models that do not contain feedback loops, and a simultaneous-equations-based approach, used for models that contain a feedback or algebraic loop, where the output of a block depends on the input, yet that very input depends, usually indirectly, on the same block’s output. To determine whether a model contains a feedback loop, a node-arc connectivity matrix is constructed and a recursive function used to build possible tours through the model diagram that either end in an output block, denoting the absence of a loop, or a repeated block/node, signifying the presence of a loop. In addition, a direct signal propagation function is added to the system model class, and data-operation functions are added to the derived block classes that operate on input signals and generate output signal data.

### Chapter 20, Graph Drawing
Leads the developer through the process of adding a graph-drawing window to graphically display the numerical data stored in an output block. Six incremental steps are taken to add the graph-drawing-related functionality to the project: (1) structure is added to display an empty view window associated with the output block, (2) existing classes are supplemented with methods and variables to access the output block’s numerical data, (3) data is initially plotted as a text string in the view window, (4) numerical data is plotted as graphical curves in the view window, (5) button-based functionality is added to the output block’s dialog window to allow the user to display output in a variety of forms, and (6) an output block and its related view window are properly deleted.

### Chapter 21, Block Operations
Adds key block-based data-operation functions that operate on input signals and generate dimensionally consistent output signals. Block operations are finalized for the Derivative and Integrator (Continuous) blocks; the Divide, Gain, and Sum (Math Operations) blocks; the Output (Sink) block; and the Constant, Linear Function, and Signal Generator (Source) blocks.

### Chapter 22, Preparing for Feedback-Based Signal Propagation
Makes the necessary preparations to the software structure through the introduction of member methods and variables for the computation of a model containing feedback or algebraic loops. In general, a system of nonlinear equations of the form, F(x(t)) = x(t) − f(x(t)) = 0, is to be constructed, where F(x(t)) is the generalized system vector, x(t) is the generalized output signal vector, and f(x(t)) is the generalized block operation function vector. A solution or root, x(t), to the system is sought using a Newton-method-based solver, which is a vector of system signals at the current time-step t ∈ [t0, tf], where t0 and tf are the initial and final time points of the simulation, respectively. In addition, functionality is added
