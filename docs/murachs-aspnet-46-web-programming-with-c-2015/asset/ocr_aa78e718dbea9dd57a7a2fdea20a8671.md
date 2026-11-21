# How to work with alerts

The first table in figure 10-11 shows some of the Bootstrap CSS classes that you can use to create alerts, along with an HTML5 data attribute that you can use with alerts. In its simplest form, an alert can consist of an element such as a div that contains text and has the alert class applied to it. In most cases, though, an alert will be more complex like the one shown in this figure. In addition to text, this alert contains a close button and a link. It’s also given a context.

You should notice four things about this alert. First, the base alert class is applied to the div element that contains the alert. An alert-context class that provides the appropriate color for the alert is also applied to this div, as well as the alert-dismissible class that provides for closing the alert.

Second, the close class is applied to the HTML button within the div element. This class provides for closing the alert. Also, the data-dismiss data attribute of this button tells Bootstrap to dismiss the alert when the button is clicked. Note that even though this button is coded first in the HTML, it displays in the far right corner of the alert.

Third, the text of the close button uses the &times; character entity instead of the letter “X”. This is the HTML5 character entity for the multiplication sign, and it’s often recommended that you use it for close buttons because it lays out better. However, screen readers for the visually impaired will read this character entity as the word “multiplication”. Because of that, you should include an aria attribute such as

```
aria-label="Close Success dialog box"
```

when you use this character entity.

Finally, the alert-link class is applied to the link in the alert so the link matches the styling of the alert itself. In this case, since the alert uses the success context class, the alert-link class styles the link to match that class.

When you work with alerts in Visual Studio, you might notice that IntelliSense displays two similar classes: alert-dismissible and alert-dismissable. Although either class will work, the Bootstrap documentation uses the alert-dismissible class as shown here.

# How to work with breadcrumbs

Figure 10-11 also shows how to create breadcrumbs. As you can see in the example in this figure, breadcrumbs provide navigation links that are relative to the user’s current location in a website. Here, the breadcrumbs are coded as an ordered list. Notice that the active class has been applied to the last item in the list. This class indicates the current page, and it displays the text of the item in a different color than the other items. Also notice that the last item doesn’t contain a link.

In addition to creating breadcrumbs using HTML and Bootstrap classes, you can create them dynamically using server-side code. You’ll learn how to do that later in this chapter.