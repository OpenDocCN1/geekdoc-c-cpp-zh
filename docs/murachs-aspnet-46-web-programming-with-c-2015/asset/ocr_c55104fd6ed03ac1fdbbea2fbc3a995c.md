# The classes of the Bootstrap grid system

To create responsive web applications, Bootstrap uses a grid system that’s based on containers, rows, and columns. A container contains one or more rows, and a row can contain up to 12 columns. Bootstrap provides predefined CSS classes to work with its grid system. The most important of these classes are presented in the first table in figure 3-16.

To start, you use the container and container-fluid classes to identify the main content of the page. The difference between them is that an element that uses the container class is centered in the screen and has a specific width in pixels based on the viewport’s width. This is sometimes called a boxed layout. An element that uses the container-fluid class, by contrast, is always the same width as the viewport. This is sometimes called a full width layout.

The main content of a page should be divided into rows using the row class. Then, within each row, you can code elements with one or more of the column classes that control how the content in the row is displayed. Each class specifies one of the screen sizes listed in the second table in this figure, along with the number of columns that the element should span.

To understand how this works, the first example in this figure shows a div element that uses the col-md-4 class. This means that when the element is displayed on a desktop whose width is less than 1200 pixels, it will occupy four of the twelve possible columns. Note that if the element is displayed on a desktop whose width is greater than or equal to 1200 pixels, it will also occupy four columns. That’s because if a class isn’t specified for a screen size, the column count of the next smallest screen size that is specified will be used.

The second example is similar, except that it specifies a second class for a desktop whose width is greater than or equal to 1200 pixels. In this case, the element will occupy only three columns at that width but four columns at the narrower width.

Notice that neither of these examples includes classes for smaller devices like tablets and phones. Because of that, the element will occupy all twelve columns in these devices, since that’s the default.

You can also use CSS classes to move an element to the right a specified number of columns. To do that, you use a class that indicates the screen size and the number of columns that the element should be offset. This is illustrated in the third example in this figure. Here, the element will occupy four columns on a large screen just as in the first two examples. However, the column will be offset one column to the right.

If you’ve found this hard to visualize, don’t worry. The next figure will present an example that demonstrates how the grid system works.