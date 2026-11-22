object contains all the CSS styles that you assign to the element. In this case, we are most interested in the display style. Therefore, this.style.display means “the display style of the show_e ID,” and we are setting the value of the display style to none when the text itself is clicked.

But three actions also occur within the onclick attribute. The other two actions begin with document.getElementById() and include a specific ID name within the parentheses. We use document.getElementById() instead of this because the second and third actions set CSS style properties for elements that are not the parent element. As you can see in the snippet, in the second and third actions, we are setting the display property values for the element IDs hide_e and elevation. When users click the currently visible <div> called show_e, the following happens:

+   - The <div> element called show_e becomes invisible.
+   - The <div> element called hide_e becomes visible and is displayed as a block.
+   - The <div> element called elevation becomes visible and is displayed inline.

Figure 9.4 shows the result of these actions.

![](bbox=[0.07, 0.44, 0.74, 0.86])

FIGURE 9.4 When Show Show Elevation is clicked, the visibility of it and other <div> elements changes based on the commands in the onclick attribute.