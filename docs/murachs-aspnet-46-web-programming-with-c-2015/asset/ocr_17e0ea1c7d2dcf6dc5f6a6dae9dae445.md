# How to use the button controls

Most web forms have at least one button control that the user can click to submit the form to the server for processing. That button is commonly called a submit button. In the topics that follow, you’ll learn how to use all three of the ASP.NET button controls: buttons, link buttons, and image buttons.

# How to use buttons, link buttons, and image buttons

Figure 6-8 presents the three types of button controls. These controls differ only in how they appear to the user. This is illustrated by the three buttons shown in this figure. As you can see, a button displays text within a rectangular area. A link button displays text that looks like a hyperlink. And an image button displays an image.

This figure also presents the aspx for the three buttons that are illustrated. For the button and link button, the Text property provides the text that’s displayed for the control. For the image button, the ImageUrl property provides the URL address of the image that’s displayed on the button. To make an image button accessible to the visually impaired, you should also code its AlternateText property.

When a user clicks one of the button controls, ASP.NET raises two events: Click and Command. Then, you can provide event handlers for one or both of these events. The Click event is raised before the Command event. In this figure, you can see an event handler for the Click event of the Add to Cart button.

Note that the event handler for the Click event receives two arguments. The sender argument represents the control that was clicked. Because this argument has a type of object, you need to cast it to a button control if you want to access the properties and methods of the control. You might want to do that, for example, if you code a method that handles the processing for more than one button. Then, you can use the ID property of the control to determine which button was clicked.

The second argument that’s passed to the event handler of a Click event is the e argument, which contains information about the event. You aren’t likely to use this second argument for buttons and link buttons, because it doesn’t contain much information. For an image button, on the other hand, you can use this argument to determine where the user clicked on the image. To do that, you can use the X and Y properties of the e argument, which return the X and Y coordinates for where on the image the user clicked.

Of course, the Click and Command event handlers are executed only if the page posts back to itself. In contrast, if a value is specified for the PostBackUrl property, the page at the specified URL is executed and displayed. This is the cross-page posting feature you learned about in chapter 4.