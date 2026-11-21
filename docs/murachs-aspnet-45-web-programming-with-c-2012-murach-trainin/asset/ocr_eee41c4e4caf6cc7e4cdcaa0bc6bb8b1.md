# How to use the CSS Properties window

Figure 3-16 presents the CSS Properties window. This window makes it easy to analyze the styles that have been applied to an element in the Designer. This is useful when the styles for an element aren't working the way you want them to. This window also makes it easy to modify a style.

The CSS Properties window is divided into two panes. When you select an element in Design view, the Applied Rules pane lists the rule sets that have been applied to the element. In addition, the CSS Properties pane lists all of the properties that can be applied to the element. Then, if you click on the Summary button at the top of the window, only those properties that have been applied to the element are displayed.

In this figure, for example, the drop-down list is selected in the Designer, and the Applied Rules pane shows that the rule sets for the body element, the “entry” class, and the ddlMonthlyInvestment id have been applied to it. In addition, the CSS Properties pane shows the properties that have been applied to the element. These properties are grouped by the same categories that are used in the New Style and Modify Style dialog boxes.

In this case, the font-family and font-size properties are set by the rule set for the body, the margin-bottom, margin-left, and width properties are set by the rule set for the “entry” class. And the width property is set again by the rule set for the id. But since an id selector is more specific than a class selector, the second width property overrides the first, which is indicated by the line through the first width property.

To use this window to modify a style, you can select the rule set in the Applied Rules pane to display a style properties in the CSS Properties pane. Then, you can click on a property to select it and change the value of the property in the column to its right. Because of the use of categories, this is similar to modifying the style in the Modify Style dialog box.