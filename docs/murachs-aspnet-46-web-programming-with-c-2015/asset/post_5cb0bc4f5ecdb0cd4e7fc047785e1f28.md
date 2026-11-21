
## How to work with the Bootstrap CSS classes for forms

Bootstrap also provides some predefined CSS classes for working with the labels and controls of a form. The table in figure 3-18 presents some of the most important of these classes.

To start, you can use the form-vertical or form-horizontal class to determine the layout of the labels and controls on the form. With a vertical layout, the labels and controls stack on top of each other and the controls span the width of the viewport, as shown in the first example in this figure. With a horizontal layout, you use the grid system that you learned about in the last topic to align labels and controls horizontally, as shown in the second example in this figure. Notice in the HTML for the form with the vertical layout that the form element doesn't use the form-vertical class. That's because this is the default layout for form elements.

You use the form-group class with both vertical and horizontal layouts. This class groups labels and controls that go together, and it determines the spacing for those controls. You can see how this class is used in both of the examples in this figure. Note that this class is assigned to a div element that contains the label and control that go together. Also note that when you use this class, it defines a row in the grid. Because of that, you don't have to use the row class.

You use the form-control class to apply styling to input, textarea, and select HTML elements. The styling this class applies not only makes these elements more attractive, but more useful on mobile devices. For example, it makes them taller than unstyled HTML elements. It also makes them span the width of the viewport in a vertical layout or the width of the column span in a horizontal layout. This makes the controls easier to use on touch screens.

As I mentioned, you use the grid system to align the controls in a horizontal layout. In the HTML for the horizontal layout shown in this figure, for example, you can see that the label elements use the col-sm-2 class. In addition, the input elements that define the text boxes are coded within div elements that use the col-sm-10 class. That way, the labels will each span two columns on tablets, desktops, and large desktops, and the controls will each span ten columns. Because a column class isn't assigned for phones, however, the labels and controls will be stacked when displayed on a phone. In other words, since the layout uses the grid system, it is responsive.

You use the last class, control-label, to apply styling to a label that's grouped with a control. In most cases, you'll only use this class with the horizontal layout.

## Some of the Bootstrap CSS classes for working with forms

| Class | Description |
|---|---|
| form-vertical | The form labels and controls stack vertically. This is the default for forms. |
| form-horizontal | Used with the grid system to align labels and controls in a horizontal layout. |
| form-group | Applies spacing to labels and controls that go together. Behaves as a grid row with the form-horizontal class, so you don’t need to use the row class. |
| form-control | Applies styling to input, textarea, or select controls in a form. |
| control-label | Applies styling to a control’s label. Used with the form-horizontal class. |

## A form with two text boxes in vertical layout

![](img/5cb033197cf93d63092d2de16fc45438_134_0.png)

## The HTML for the form

```
<form id="form1" runat="server">
    <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" class="form-control" id="email" />
    </div>
    <div class="form-group">
        <label for="pwd">Password:</label>
        <input type="password" class="form-control" id="pwd" />
    </div>
</form>
```

## A form with two text boxes in horizontal layout

![](img/5cb033197cf93d63092d2de16fc45438_134_1.png)

## The HTML for the form

```
<form id="form1" runat="server" class="form-horizontal">
    <div class="form-group">
        <label class="control-label col-sm-2" for="email">Email:</label>
        <div class="col-sm-10">
            <input type="email" class="form-control" id="email" />
        </div>
    </div>
    <div class="form-group">
        <label class="control-label col-sm-2" for="pwd">Password:</label>
        <div class="col-sm-10">
            <input type="password" class="form-control" id="pwd" />
        </div>
    </div>
</form>
```

## How to work with the Bootstrap CSS classes for other HTML elements

The grid and form classes that you learned about in the last two topics allow you to set the basic structure of a web page and control the layout for different viewport sizes. Bootstrap also provides many CSS classes for styling individual elements and components. You’ll learn more about these classes in chapter 10. For now, figure 3-19 presents some of the most common classes, like those for styling buttons and images.

The example in this figure shows how some of these classes work. Here, the HTML starts with a div element that uses the container class. This centers the page and adjusts its size based on the size of the viewport. Then, the header element uses the jumbotron class, which makes the header appear as a large grey box with rounded corners. It also gives the text in the h1 element within the header element a larger font.

Two additional classes are used to style the image within the header. First, the img-rounded class causes the image to be displayed with rounded corners, even though the original image doesn’t have rounded corners. Note that this won’t work in older versions of Internet Explorer. Second, the img-responsive class causes the size of the image to be adjusted as the size of the viewport changes. That way, the entire image is always visible in the viewport.

Next, this example uses the form-vertical class by default, which, along with the form-group class, provides appropriate spacing and styling for the elements in the form. Note that the elements in the form aren’t full screen and vertically stacked like they were in the vertical form example of the last figure. That’s because the form elements in this example don’t use the form-control class. This shows that, even though the form CSS classes are designed to go together, sometimes you might not use all of them to get the look you want.

Within the form group, the example in the figure uses the text-info class to make the text in the span element blue. Then, it uses some of the button classes to style the Yes and No buttons. The btn class provides the basic size and rounded corners. The btn-default class makes the No button white with a border. And the btn-primary class adds emphasis to the Yes button by making it blue with white text.

## Some of the Bootstrap CSS classes for working with buttons

| Class | Description |
|---|---|
| btn | Produces a simple grey button with dark text and rounded corners. |
| btn-default | Changes the background color to white and adds a border. |
| btn-primary | Adds emphasis by changing the background color to blue and the text to white. |

## Some of the Bootstrap CSS classes for working with images

| Class | Description |
|---|---|
| img-rounded | Adds rounded corners to an image. Doesn't work in older versions of IE. |
| img-responsive | Makes the image automatically adjust to fit the size of the viewport. |

## Some other common Bootstrap CSS classes

| Class | Description |
|---|---|
| text-context | Classes that use color for emphasis. Includes text-danger (red), text-warning (yellow), and text-info (blue). |

## A form with a jumbotron, an image, and two buttons

![](img/5cb033197cf93d63092d2de16fc45438_136_0.png)

## The HTML for the form

```html
<div class="container">
    <header class="jumbotron">
        <img id="logo" alt="Murach logo" src="Images/MurachLogo.jpg"
            class="img-rounded img-responsive" />
        <h1>Future Value Calculator</h1>
    </header>
    <main><form id="form1" runat="server">
        <div class="form-group">
            <span class="text-info">I accept the terms for this site:</span>
            <button id="btnYes" runat="server"
                class="btn btn-primary">Yes</button>
            <button id="btnNo" runat="server"
                class="btn btn-default">No</button>
        </div>
    </form></main>
</div>
```
