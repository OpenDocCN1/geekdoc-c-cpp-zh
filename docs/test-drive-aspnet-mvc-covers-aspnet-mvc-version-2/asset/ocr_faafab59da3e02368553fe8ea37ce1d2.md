from within the FormCollection to a new Topic. Once fully constructed, we want to add a message to TempData that the topic was successfully added on line 14. The test now passes.

Next, we’ll see how to create a view for this. This view will be different: we’ll make our color selector more visually interesting than just a drop-down list by using a JavaScript library called jQuery.

# 4.3 Adding a Little Color with jQuery

Creating a drop-down with a thousand colors doesn’t seem like a good option, nor does letting people specify any color they want (because some might not exist). So, it’s time to introduce a little jQuery to help us with this problem.

jQuery is a popular open source JavaScript library that comes prepackaged with ASP.NET MVC. It helps us make prettier and more interactive web pages. jQuery is also very helpful in adding Ajax support to our sites. jQuery is supported by multiple web frameworks.

If you have never used or heard of jQuery before, I suggest taking a look at http://jquery.com because lots of tutorials are available online. For a more in-depth reference, jQuery in Action [BK10] is a good resource. However, our usage is going to be fairly trivial, and a basic knowledge of JavaScript will be enough to continue.

jQuery has a host of plug-ins that allow us to leverage other people’s work. There is a simple and easy-to-use color wheel plug-in called ColorPicker.1 Download and add the colorpicker.js file to your /Scripts/ directory. Next, add colorpicker.css to your Content directory to add the styling. Also, add the images folder and its contents to your Content directory.

You’ll have to do a find and replace in the colorpicker.css file to change the directory that the images are located in. Replace ../images/ with ../content/images/.

Before we get to generating the Create view—/Views/Topic/Create.aspx—we’ll add some code to wire up the color picker in the site’s master layout file Site.Master.

1. http://www.eyecon.ro/colorpicker/