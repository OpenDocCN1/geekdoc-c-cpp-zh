![](bbox=[0.146, 0.085, 0.439, 0.363])

FIGURE 12-4 The BarChart control in action.

Each bar is fully represented by an element in the Items collection. In addition, the BarChart control features a few style properties, as Table 12-4 details.

| Property | Description |
|---|---|
| BarStyle | The style of the whole row that contains the bar |
| LabelStyle | The style of the label |
| SubTitleStyle | The style of the subtitle in the control's header |
| TitleStyle | The style of the title in the control's header |
| ValueStyle | The style of the element displaying the value rendered |

The attributes of all style properties are applied in the Render method, as in other data-bound controls.

# The BarChart Item Object

The user interface of the BarChart control is created in the overloaded version of CreateChildControls.

```
protected override int CreateChildControls(
    IEnumerable dataSource, bool dataBinding)
{
    return CreateControlHierarchy(dataSource, dataBinding);
}
```