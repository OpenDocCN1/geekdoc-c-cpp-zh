property name by selecting the Scalar Property Format . Display Name item from the right-click context menu.
As with most designers in Visual Studio, the Toolbox and Properties
tool windows are integral parts of working with the designer. The
Toolbox (as shown in Figure 27-8) contains three controls: Entity,
Association, and Inheritance. How to use these controls with the
designer is covered shortly. The Properties tool window displays the
properties of the selected items in the designer (an entity, association,
or inheritance), enabling you to modify their values as required.

![](bbox=[0.393, 0.3, 0.606, 0.49])

# FIGURE 27-8

In addition to the Toolbox and Properties tool windows, the Entity
Framework designer also incorporates two other tool windows specific
to it — the Model Browser tool window and the Mapping Details tool
window — for working with the data.
The Model Browser tool window (as shown in Figure 27-9) enables
you to browse the hierarchy of both the conceptual entity model of the
database and its storage model. Clicking an element in the Store model
hierarchy shows its properties in the Properties tool window; however,
these can’t be modified (because this is an entity modeling tool, not a
database modeling tool). The only changes you can make to the Store
model is to delete tables, views, and stored procedures (which won’t
modify the underlying database). Clicking elements in the Conceptual
model hierarchy also shows their properties in the Properties tool
window (which can be modified), and its mappings display in the
Mapping Details tool window. Right-clicking an entity in the hierarchy
and selecting the Show in Designer menu item from the context menu
brings the selected entity/association into view in the designer.