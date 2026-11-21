# A FormView control after a data source has been assigned

![](bbox=[0.155, 0.115, 0.345, 0.255])

# A FormView control in template-editing mode

![](bbox=[0.155, 0.315, 0.63, 0.535])

# How the FormView control differs from the DetailsView control

+   - The DetailsView control can be easier to work with, but the FormView control provides more formatting and layout options.
+   - The DetailsView control can use BoundField elements or TemplateField elements with templates that use data binding expressions to define bound data fields. The FormView control can use only templates with data binding expressions to display bound data.
+   - The DetailsView control renders each field as a table row, but the FormView control renders all the fields in a template as a single table row.

# Description

+   - A FormView control is similar to a DetailsView control, but its templates give you more control over how its data is displayed. To accomplish that, all the columns in the data source can be laid out within a single template.
+   - After you create a FormView control and assign a data source to it, you can edit the control's templates so the data is displayed the way you want.