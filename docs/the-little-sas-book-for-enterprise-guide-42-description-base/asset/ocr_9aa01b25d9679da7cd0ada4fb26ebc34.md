# Chapter 3: Changing the Way Data Values Are Displayed 197

When you specify the data values, you have some choices. Under **Type**, click the down-arrow (⌄) to open the pull-down list and select either **Discrete** (if you have a single value) or **Range**. In this example, you can see the label Pip-squeak will be substituted for a range of values up to 500.

![](bbox=[0.41, 0.13, 0.83, 0.39])

You can make ranges inclusive or exclusive. In this example, the label Middling maps to values from 500 up to (but excluding) 4000. If you see a red X over ranges at the top of the window, it means that your ranges are overlapping and you will probably want to make one of them exclusive.

You can specify a label to be used for special values by clicking the arrow in the box labeled **Values**. For discrete values, you can select **All Other Values** or **Missing Values**. For ranges, you can select **Low** (the lowest possible value) and **High** (the highest). In this window, the label Stupendous has been mapped to data values from 4000 to High. When you are satisfied with the format labels and ranges, click **Run** to create the format.

![](bbox=[0.41, 0.45, 0.83, 0.7])

Unlike character formats, numeric formats do not begin with a dollar sign. However, they do end with a period, so the name of this format will be HeightGroup.

# Using custom formats You can apply a user-defined format to a variable in the same ways you apply standard formats: in a Data Grid, a task, or a query. The next section shows the HeightGroup format being applied in a List Data task.