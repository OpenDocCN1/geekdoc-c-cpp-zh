
![](img/505bcd46a30c0c14db2ecd47c17ee6c5_228_0.png)

FIGURE 5.6 Creating a new Solution Explorer view.

## Class View

The Class View window is similar in design and function to the Solution Explorer window. It, too, provides a hierarchical view of project elements. However, the view here is not based on the physical files that constitute a solution or project; rather, this window provides a logical view based on the relationships of the various namespaces, types, interfaces, and enums within a project.

The Class View window is composed of four major visual components: a toolbar, a search bar, a tree view of types (called the objects pane), and a members pane, as shown in Figure 5.7.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_229_0.png)

FIGURE 5.7 The Class View window.

## Toolbar

The Class View window’s toolbar provides easy access to command buttons for adding virtual folders, moving forward and back through the objects pane items, and controlling which objects are displayed.

Table 5.4 describes the various Class View toolbar buttons.

| Icon | Description |
| --- | --- |
| | Class View New Folder. Creates a virtual folder used to organize objects within the objects pane. |
| | Back. Causes the previously selected item to become the currently selected item. |
| | Forward. Causes the most recently selected item to become the currently selected item. This button is available only after you’ve used the Back button. |
| | Class View Settings. Displays a drop-down that allows selection of object types to display within the objects pane and the members pane. The available options include these: Show Base Types, Show Project References, Show Hidden Types and Members, Show Public Members, Show Protected Members, Show Private Members, Show Other Members, and Show Inherited Members. |
| | View Class Diagram. Creates a class diagram project item and launches the viewer for that item. All the types contained within the project are automatically added to the diagram. |

TABLE 5.4 Class View Toolbar Buttons

## Search Bar

The search bar is a drop-down text box that provides a quick and easy way to filter the objects shown in the objects pane. When a search term (such as type name or namespace name) is entered, the Class View window clears the objects pane and then repopulates it with only those objects that match the search term. Figure 5.8 shows the results of a search for ITransition.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_230_0.png)

FIGURE 5.8 Filtering the objects pane.

To restore the Objects pane and remove the filter, click the Clear Search button to the right of the Search button.

Recent search terms are saved for reuse in the drop-down list.

## Objects Pane

The objects pane encloses a tree of objects grouped, at the highest level, by project. Each object is identified by an icon and by its name. Expanding a project node within the tree reveals the various types contained within that project. Further parent-child relationships are also visible, such as the namespace-to-class relationship and the type-to-parent-type relationship.

Table 5.5 shows the icons used in the Objects pane.

| Icon | Description |
| --- | --- |
| | Class/struct |
| | Delegate |
| | Enum |
| | Namespace |
| | Module |
| | Interface |

TABLE 5.5 Objects Pane Icons

Certain signal images are also overlaid on top of these icons to visually represent scope and access information for each object. These access type signal icons are described in Table 5.6.

| Icon | Description |
| :--- | :--- |
| Padlock | Private |
| Shield | Internal/friend |
| (None) | Public |
| Star | Protected |

TABLE 5.6 Scope/Access Signal Icons

The depth of the various levels shown for each object is dictated by the view settings in place at the time. For example, turning on the Show Base Types option appends an additional base type level to the tree for each type. The objects pane’s principal duty is to allow quick and easy navigation back and forth through the object tree for each project. It exposes, in other words, an object-oriented view of each project.

Right-clicking within the objects pane displays the shortcut menu, which is useful for quickly re-sorting and organizing items in the Class View window. These are the Sort/Group options available:

- **Sort Alphabetically**—The projects, namespaces, and types in the objects pane are sorted in ascending, alphabetic order.
- **Sort by Object Type**—The types in the objects pane are alphabetically sorted by their general classification (for example, in the following order: classes, enums, interfaces, structs).
- **Sort by Object Access**—The members are sorted by their access modifiers (public, private, protected, and so on).
- **Group by Object Type**—Another folder level is added to the tree for each distinct object type present. For example, if a project contains both class and interface types, a class folder and an interface folder are displayed in the objects pane tree, with their correlated types contained within.

## Members Pane

The members pane reacts to the selections made in the objects pane by displaying all the members (properties, events, constants, variables, enums) defined on the selected type. Each member has a distinctive icon to immediately convey information such as scope and type; even member signatures show up here. (Note that the same signal icons used by the objects pane, and documented in Table 5.7, are used here as well.)

| Icon | Description |
| :--- | :--- |
| [Icon] | Constant |
| [Icon] | Method/function |
| [Icon] | Property |
| [Icon] | Field |

TABLE 5.7 Members Pane Icons

The members pane is ideal for quickly visualizing type behavior and attributes: Just select the class/type in the objects pane and browse its members in the members pane.

## Note

Many developers find that the bulk of their development tasks are more easily envisioned and acted on within the Class View window rather than in the Solution Explorer window. The available actions among the two are virtually identical, but the Class View window provides a much more code-focused perspective of your projects. Developers can spelunk through inheritance trees and see, at a glance, other various members implemented on each defined type within their projects. The downside to using the Class View is that source code control information is not visually surfaced here.

The members pane also exposes the ability to immediately view the definition code for a member, to find every code location where the selected member is referenced, and to launch the Object Browser with the primary node for the member already selected for you.

The capability to alter the filter and display settings is also presented here. Figure 5.9 illustrates all the available commands on this menu.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_232_0.png)

FIGURE 5.9 The members pane context menu.

## Server Explorer

The Server Explorer window serves two purposes: it exposes various system services and resources that reside on your local machine and on remote machines, and it provides access to data connection objects. This tool also allows for direct management of Azure cloud-based resources and services and SharePoint instances.

As with the other Visual Studio explorer windows, the systems, services, resources, and data connections are viewed in a graphical tree format. Systems appear under a top-level Servers node (your local machine shows up by default), data connections appear under a top-level Data Connections node, Azure resources appear under an Azure node, and so on.

## Note

The Server Explorer window content and configuration are not specific to a solution or project. Server Explorer settings are preserved as part of the IDE environment settings and are thus not subject to change on a per-solution (or project) basis.

The toolbar at the top of the Server Explorer window provides one-click access for adding a data or server connection or connecting to your Azure subscription (see Figure 5.10). You can also force a refresh of the window contents. (A button is provided to cancel the refresh because querying remote machines might be a lengthy process.)

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_233_0.png)

FIGURE 5.10 The Server Explorer window.

## Data Connections

Data connections represent a physical connection to a local or remote database. Through an established connection, you can gain access to and manipulate the various objects within a database. Each category of object shows up as a folder node under the Data Connections node. The tree items under each node allow you to directly interact with their physical database counterparts through a suite of designers and editors. These tools are covered in depth in Chapter 13, “Working with Databases.”

In Figure 5.10, we have connected to a SQL Server 2014 database and have access to the following objects within Server Explorer:

- Tables
