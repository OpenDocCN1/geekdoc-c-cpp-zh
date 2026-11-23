```
{
    case "Projects":
        // Define a Style for the Projects
        // DataTable or List to be used by
        // the DataGrid when displaying projects.

        dgtsStyle = new DataGridTableStyle();
        // Specify that it is to be applied whenever
        // a data object named Projects is assigned
        // to the DataGrid's DataSource property.
        dgtsStyle.MappingName = "Projects";

        // Add columns.
        // Specify:
        // Column/field name
        // Column header
        // Column width in pixels

        dgtsColumn = new DataGridTextBoxColumn();
        dgtsColumn.MappingName = "strName";
        dgtsColumn.HeaderText = "Name";
        dgtsColumn.Width = 100;
        dgtsStyle.GridColumnStyles.Add(dgtsColumn);

        dgtsColumn = new DataGridTextBoxColumn();
        dgtsColumn.MappingName = "dateStart";
        dgtsColumn.HeaderText = "Start";
        dgtsColumn.Width = 50;
        dgtsStyle.GridColumnStyles.Add(dgtsColumn);

        dgtsColumn = new DataGridTextBoxColumn();
        dgtsColumn.MappingName = "dateEnd";
        dgtsColumn.HeaderText = "End";
        dgtsColumn.Width = 50;
        dgtsStyle.GridColumnStyles.Add(dgtsColumn);

        dgtsColumn = new DataGridTextBoxColumn();
        dgtsColumn.MappingName = "cTasks";
        dgtsColumn.HeaderText = "Tasks";
        dgtsColumn.Width = 50;
        dgtsStyle.GridColumnStyles.Add(dgtsColumn);

        // Add the style to the DataGrid.
        dgridTarget.TableStyles.Add(dgtsStyle);

        break;
    case "Tasks":
        break;
    default:
        break;
}
}
```