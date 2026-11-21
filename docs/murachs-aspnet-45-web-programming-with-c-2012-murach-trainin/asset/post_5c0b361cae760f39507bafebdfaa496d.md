
## The New Style dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_126_0.png)

## How to create a new style

- From Design view, open the New Style dialog box by choosing the FORMAT->New Style command or by selecting Apply New Style from the Target Rule drop-down list in the Formatting toolbar. You can also open this dialog box from the Apply Styles window in the next figure.
- In the New Style dialog box, enter or select the Selector for the style, select Existing Style Sheet from the Define In list, and use the Browse button for the URL entry to find the style sheet you want the new style to be placed in.
- To specify the rules for the style, select a Category and set the values for the properties in that category. Then, continue with any of the other categories.

## How to modify a style

- In the Editor for a style sheet, right-click in a style and select Build Style or click on the Build Style button in the Style Sheet toolbar. You can also open this dialog box from the Apply Styles window in the next figure.
- In the Modify Style dialog box, select a category and set or reset the values for the properties in that category. Then, continue with any of the other categories.

## Description

- The New Style and Modify Style dialog boxes let you set all the rules for a style. This can make it easier if your knowledge of properties is limited.

## How to use the Apply Styles window

This chapter ends by showing how to use three windows that are designed for working with styles. Each of these can be useful in some circumstances. So, here’s a quick tour of them, starting with the Apply Styles window in figure 3-15.

In this example, the Apply Styles window shows the styles for the external style sheet named Styles.css that has been applied to the Future Value form. Note that the Apply Styles window is only displayed when a form is open in one of the Designer views, and the Apply Styles window only shows the styles for class and id selectors. However, if you click on an element in the Designer and a rule set has been set up for that element type, the selector for the rule set is shown at the bottom of the window in the Contextual Selectors section, like the h1 selector in this example.

When the Apply Styles window is open, you can move the pointer over a style to see its rules. You can also use the drop-down list for a style to start a new style or modify the style. Those are easy ways to open the New Style and Modify Style dialog boxes. If you want to delete a style, you can use the drop-down list for that too.

As the Apply Styles window implies, you can also use it to apply styles. This works best for class styles. Then, if you select one or more elements and click on a style for a class, Visual Studio adds the required class attribute to the selected elements.

If you’re using one external style sheet for all styles, the Apply Styles window will look the way it does in this figure. But if you’re using more than one external style sheet, embedded styles, or inline styles, those styles will also be shown in the Apply Styles window. That makes it easy to delete the styles that you don’t want.

## The Apply Styles window

![](img/5851b0288f4f8850a77a096ee3768af3_128_0.png)

## How to display the Apply Styles window

- In any of the Designer views, use the VIEW > Apply Styles command.

## How to use the Apply Styles window

- To view the properties for a style, just point to the style in the Apply Styles window.
- To apply a class style to one or more elements, select the elements and click on the style in the Apply Styles window. That adds the appropriate class attribute to the HTML for the elements.
- To apply one or more class styles to a single element, select the element, hold down the Ctrl key, and click on the styles that you want to apply in the Apply Styles window. Repeat this process to remove one or more classes from an element.
- To start a new style, click the New Style button in the Apply Styles toolbar. Or, select any style and choose New Style from its drop-down list.
- To modify an existing style, select it and choose Modify Style from its drop-down list.
- To delete a style, select it and choose Delete Style from its drop-down list.
- To remove all class and inline styles for selected elements, click Clear Styles. This removes the class and style attributes from the elements.

## Description

- The Apply Styles window lets you work with the styles defined in external style sheets as well as embedded styles and inline styles. It lists the styles for class and id selectors.
- The Apply Styles window has a toolbar that lets you create a new style, attach a style sheet to the current page, or control how the styles are displayed in the window.

## How to use the CSS Properties window

Figure 3-16 presents the CSS Properties window. This window makes it easy to analyze the styles that have been applied to an element in the Designer. This is useful when the styles for an element aren't working the way you want them to. This window also makes it easy to modify a style.

The CSS Properties window is divided into two panes. When you select an element in Design view, the Applied Rules pane lists the rule sets that have been applied to the element. In addition, the CSS Properties pane lists all of the properties that can be applied to the element. Then, if you click on the Summary button at the top of the window, only those properties that have been applied to the element are displayed.

In this figure, for example, the drop-down list is selected in the Designer, and the Applied Rules pane shows that the rule sets for the body element, the "entry" class, and the ddlMonthlyInvestment id have been applied to it. In addition, the CSS Properties pane shows the properties that have been applied to the element. These properties are grouped by the same categories that are used in the New Style and Modify Style dialog boxes.

In this case, the font-family and font-size properties are set by the rule set for the body, the margin-bottom, margin-left, and width properties are set by the rule set for the "entry" class. And the width property is set again by the rule set for the id. But since an id selector is more specific than a class selector, the second width property overrides the first, which is indicated by the line through the first width property.

To use this window to modify a style, you can select the rule set in the Applied Rules pane to display a style properties in the CSS Properties pane. Then, you can click on a property to select it and change the value of the property in the column to its right. Because of the use of categories, this is similar to modifying the style in the Modify Style dialog box.

## The CSS Properties window

![](img/5851b0288f4f8850a77a096ee3768af3_130_0.png)

## How to display the CSS Properties window

- In any of the Designer views, use the VIEW > CSS Properties command.

## How to use the CSS Properties window

- To review the properties for an element, select it and click the Summary button. Then, the Applied Rules pane shows all of the rule sets that have been applied to the element, and the CSS Properties pane shows all of the rules that have been applied. If a rule has been overridden, it is crossed out in the CSS Properties pane.

- To modify the styles for an element in the Designer, select it. Or, to modify the styles for an existing rule set, select it in the Applied Rules pane. Then, in the CSS Properties pane, click on a property and change the value in the column to the right of it.

- To sort the properties by category, alphabetically, or by the properties that have been applied, use the buttons in the toolbar for this window.

## Description

- The CSS Properties window can be used to review the styles applied to a selected element. It can also be used to modify styles.

- This window is especially useful for analyzing the styles for a selected element when more than one rule set applies to it. Then, you can see the sequence in which the rules are applied, and any rules that are overridden are crossed out.
