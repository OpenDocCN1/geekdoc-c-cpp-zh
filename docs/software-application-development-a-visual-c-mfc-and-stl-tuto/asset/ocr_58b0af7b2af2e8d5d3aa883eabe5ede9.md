# Appendix F: Using DiagramEng

# F.1 INTRODUCTION

The DiagramEng software application provides users the means to efficiently represent mathematical equations, perform interactive and intuitive model building, and conduct control engineering experiments. The software incorporates block icons, representing model components and adjoining connections, signifying a relationship between them.

DiagramEng has been built with Microsoft Visual C++ 6.0 [1] using the Microsoft Foundation Classes (MFC) and the Standard Template Library (STL). The graphical user interface involves menus, toolbars, a block library tree-like browser for block selection, and a palette upon which a diagram, consisting of blocks and connections, can be drawn. The computation of a system model is performed either directly or iteratively through the use of a Newton-method-based nonlinear solver. A range of blocks, including the Derivative and Integrator blocks, used for numerical differentiation and integration, respectively, allow the user to model time-based linear and nonlinear differential equations.

The remainder of this Using DiagramEng document discusses functionality provided in the menus and toolbars and provides examples of how to model typical real-world engineering problems and compute results that may be visualized or saved to an output data file.

# F.2 MENUS

There are two frame-based sets of menus used in the DiagramEng application: (1) the Main frame–based menus, which include the File, View, and Help menus (Figure F.1), and (2) the Child frame–based menus (Figure F.2) which include the File, Edit, View, Model, Simulation, Format, Tools, Window, and Help menus. A listing of menu-based functionality is presented in Tables F.1 through F.13.

# F.2.1 MAIN FRAME–BASED MENUS

Tables F.1 through F.3 present information on the Main frame–based menus, File, View, and Help, as shown in Figure F.1.

# F.2.2 CHILD FRAME–BASED MENUS

Tables F.4 through F.12 present information on the Child frame–based menus, File, Edit, View, Model, Simulation, Format, Tools, Window, and Help, as shown in Figure F.2.

# F.2.3 CONTEXT MENU

The Context menu is invoked by right-clicking on a diagram entity, e.g., a block or block port, or upon the palette, and an item may be chosen from the list to perform some action. The location of the cursor at which the Context menu is invoked is used to determine the applicability of the selected action for the object concerned. Some of the invoked functions need to be preceded or followed by other necessary steps to complete the whole interactive action. For example, to perform fine movement of a diagram entity, the Fine Move Item entry should first be selected, followed by the usage of the arrow keys to move the item. The Context menu entries and their function are listed in Table F.13.