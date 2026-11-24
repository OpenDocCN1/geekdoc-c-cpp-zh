The final routine in the application, as shown in Listing 4.12, responds to the user's request to switch from CurrentCell mode to MouseMove mode.

# LISTING 4.12: Changing Modes

```
private void optAny_CheckedChanged(object sender,
EventArgs e)
{
// Clear the Labels.
this.lblDatumEvent.Text = string.Empty;
this.lblDatumType.Text = string.Empty;
this.lblDatumRow.Text = string.Empty;
this.lblDatumColumn.Text = string.Empty;
this.lblDatumName.Text = string.Empty;
this.lblDatumValue.Text = string.Empty;
this.lblDatumKey.Text = string.Empty;
this.lblDatumDataType.Text = string.Empty;
this.lblHdrKey.Visible = optCellSelection.Checked;
}
}
```

Now that we know how to obtain the necessary information to react to user input, we'll write two applications that use this information. Each application will address a common challenge associated with the DataGrid control. The first application will provide drill-down capability, while the second application will perform in-place editing.

# 4.4.8 Providing Drill-Down Capability

Our drill-down application (located in the DrillDownSameForm project) presents project information within the DataGrid control, similar to the previous application. When the user taps within a row header, thus selecting a particular project, the application's menu allows the user to request that the application drill down into the selected project.

The application drills down into the project by replacing the information in the DataGrid control with a list of the tasks required for the selected project, as shown in Figure 4.13. The application also displays the name of the selected project in a table located above the DataGrid control.

The initial display of project information within the DataGrid control uses the same database simulation routine and DataGrid styling routine we used in the previous application. Like any windows application, desktop or mobile, ours uses a context menu to allow the user to make context