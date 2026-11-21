# Tasks and the Task List Window

The TaskList object enables you to access the items currently displayed in the Task List window; each item in the window is represented by its own TaskItem object. The TaskItem object exposes methods and properties that enable you to manipulate the task items. For instance, you can mark an item as complete, get or set the line number associated with the task, and change the priority of the task.

You remove tasks from the list by using the TaskItem.Delete method and add them by using the TaskItems.Add method. The Add method allows you to specify the task category, subcategory, description, priority, icon, and so on.

Click here to view code image

```
TaskList tlist = (TaskList)twindow.Object;
tlist.TaskItems.Add("Best Practices", "Coding Style",
"Use of brace indenting is inconsistent",
vsTaskPriority.vsTaskPriorityMedium,
vsTaskIcon.vsTaskIconUser, True,
"S:\ContosoCommonFramework\Contoso.Fx.Common\Class1
- 7, True, True);
```

Table 14.8 provides an inventory of the TaskItem members.

| Property | Description |
|---|---|
| Category | The category of the task. |
| Checked | A Boolean flag indicating whether the task is marked as completed. (A check mark appears in the check box next to the task.) |
| Collection | The TaskList collection that the current TaskItem object belongs to. |
| Description | The description of the task. |
| Displayed | A Boolean flag indicating whether the task is currently visible in the Task List window. |
| DTE | A reference to the root DTE object. |
| FileName | The name of the file associated with the task (if any). |
| IsSettable | By passing in a vsTaskListColumn enum value to this property, you can determine whether that column is editable. |
| Line | The line number associated with the task. |
| Priority | A vsTaskPriority value indicating the task's priority level. Possible values include vsTaskPriorityHigh, vsTaskPriorityMedium, and vsTaskPriorityLow. |
| SubCategory | The subcategory of the task. |
| Method | Description |
| Delete | Removes the task from the Task List window. |
| Navigate | Causes the IDE to navigate to the location (for example, file and line) associated with the task. |
| Select | Selects or moves the focus to the task within the Task List window. |

TABLE 14.8 TaskItem Members

# The Toolbox

Four objects are used to programmatically interface with the Toolbox: