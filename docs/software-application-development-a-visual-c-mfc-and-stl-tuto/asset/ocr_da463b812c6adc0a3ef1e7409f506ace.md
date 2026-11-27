document interface (MDI) application, the Microsoft Foundation Classes (MFC) were used and involved the key provided classes [4]:

+   1. CDocument—class that manages the underlying data of the application
+   2. CMDIChildWnd—class that processes messages for the CView class
+   3. CMDIFrameWnd—class that provides the main frame window for all user interaction
+   4. CView—class that presents visual elements through the graphical user interface (GUI)
+   5. CWinApp—class responsible for receiving event messages

The current chapter pursues a Win32 Console Application, named ControlEng, and Chapter 2 involves the setting up of the Visual C++ application, titled DiagramEng. Then, in Chapter 3, the Visual C++ and the Win32 Console applications are merged, laying the initial class foundation, in preparation for adding further block-diagram-based engineering objects to the project.

# 1.2 BACKGROUND RESEARCH

The intended software application to be built is a block-diagram-based engineering application, allowing the user to draw block-based diagrams on a palette, to organize program and engineering work flow, to perform scientific experiments, and to model and compute control engineering problems. The interested reader should consult Modern Control Engineering by Ogata [5], Getting Started with Simulink® 6 [6], and Simulink® 6, Using Simulink® [7], for examples of typical modeling, simulation, and control engineering problems and their diagrammatic representations.

The intended application should facilitate modeling and simulation and support the computation of linear and nonlinear systems. It should also provide for the hierarchical modeling of systems and their related subsystems in block-diagram form. A GUI should allow the user to interact with the application in an intuitive manner and be consistent with typical Microsoft Windows-based [8] applications, involving, e.g., menus, toolbars, dialog windows, a Tree View control, mouse and keyboard interaction, and user-friendly in operation.

The general aim here is to build a demonstration application prototype that incorporates common features that may be found in typical control engineering applications, e.g., “Simulink®” [7]. Hence, the aforementioned references concerning control engineering in general, and Refs. [6] and [7] in particular, are useful in guiding the archetypical functionality desired of the block-diagram-based engineering tool designed here, titled DiagramEng.

# 1.3 SOFTWARE REQUIREMENTS

The software requirements, as briefly presented in the following, are a general description of the purpose of the software and its intended use, and they provide an overview of what the demonstration application should allow the user to accomplish.

The block-diagram-based engineering software application prototype, DiagramEng, should allow a mathematical, simulation scientist and control engineer, the means to organize and conduct mathematical equation representation, model building and experimental simulation, and basic control engineering, on a palette, using a visual block-diagram style involving model blocks and signal flow lines, connecting input/output (I/O) ports, to be able to determine and visualize the states of a system at each simulation time-step.

In addition, the software application should allow the user to model and compute a selection of archetypical scientific problems from the domains of mathematics, physics, and control engineering, e.g.:

+   1. Linear and nonlinear equations
+   2. Differential equations
+   3. Newtonian mechanical dynamics problems (mass–spring–damper systems)