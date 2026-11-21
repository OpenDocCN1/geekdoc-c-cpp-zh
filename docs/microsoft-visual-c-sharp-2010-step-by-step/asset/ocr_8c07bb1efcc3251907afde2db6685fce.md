change the value of these and many other properties dynamically by writing C# code that executes when the form runs.

+   2. Click the MainWindow form in the Design View window. In the Properties window, locate and click the Title property, type Middleshire Bell Ringers Association – Members, and then press Enter to change the text in the title bar of the form.

Notice that the value in the Title attribute of the form changes in the XAML pane, and the new title is displayed in the title bar of the form in the Design View window.

> Note The MainWindow form contains a child control that you will examine in the next step. If the Properties window displays the properties for a System.Windows.Controls.Grid control, click the MainWindow text on the MainWindow form. This action selects the form rather than the grid, and the Properties window then displays the properties for the System.Windows.Window control.

+   3. In the XAML pane, notice that the Window element contains a child element called Grid.

In a WPF application, you place controls such as buttons, text boxes, and labels in a panel on a form. The panel manages the layout of the controls it contains. The default panel added by the WPF Application template is a Grid, which you can use to specify exactly the location of your controls at design time. Other types of panels are available that provide different styles of layout. For example, StackPanel automatically places controls in a vertical arrangement, with each control arranged directly beneath its immediate predecessor. Another example is WrapPanel, which arranges controls in a row from left to right and then wraps the content to the next line when the current row is full. A primary purpose of a layout panel is to govern how the controls are positioned if the user resizes the window at run time; the controls are automatically resized and repositioned according to the type of the panel.

> Note The Grid panel is flexible but complex. By default, you can think of the Grid panel as defining a single cell into which you can drop controls and set their location. However, you can set the properties of a Grid panel to define multiple rows and columns (hence its name), and you can drop controls into each of the cells defined by these rows and columns. In this chapter, we keep things simple and use only a single cell.

+   4. In the Design View window, click the MainWindow form, and then click the Toolbox tab.

+   5. In the Common WPF Controls section of the toolbox, click Button, and then click in the upper right part of the form.