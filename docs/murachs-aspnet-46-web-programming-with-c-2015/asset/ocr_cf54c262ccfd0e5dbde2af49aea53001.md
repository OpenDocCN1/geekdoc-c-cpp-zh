# How to view the HTML that's sent to the browser

To view the HTML for a page that's displayed in a browser, you can use one of the techniques in figure 2-19. Although you won't need to view this code often, it gives you a better idea of what's going on behind the scenes. It can also be helpful when you need to see exactly how ASP.NET has rendered the aspx code to HTML.

You should know, though, that the HTML code in the example in this figure has been copied from the web browser into Notepad++ and then formatted to make it easier to follow. In contrast, the code that's displayed in the web browser isn't formatted so it's harder to review.

In this example, you can see some of the HTML that has been rendered for the Future Value form after the user has selected a value from the drop-down list, entered values into the text boxes, and clicked the Calculate button. This code is instructive in several ways.

First, note that this code doesn't include any aspx code. That's because the aspx has been converted to HTML. For instance, the aspx for the drop-down list in the first row of the table has been converted to an HTML select element that contains one option element for each value in the list.

Second, note that view state data is stored in a hidden input field named __VIEWSTATE. However, the value of this field is encoded so you can't read it. Because the data in view state is passed to and from the browser automatically, you don't have to handle the passing of this data in your code.

Third, note that the values that the user entered are included in the HTML. For instance, the value in the drop-down list is 50, and the value in the first text box is 3.0. This illustrates that you don't need view state to save the information that's entered by the user. Instead, view state is used to maintain the state of properties that have been set by code. For example, it's used to maintain the values that are loaded into the drop-down list the first time the user requests the form.

Fourth, note the script element that comes right after the view state data. Although the JavaScript code that it contained has been replaced with a comment, this is one of several script elements that were generated for this form. They provide the JavaScript code for validating the data in the browser.

Fifth, note that the HTML for a label server control is a span element, not a label element as you might expect. If you were able to scroll down, you would also see that the error messages for the validation controls are displayed in span elements. As you will see in the next chapter, you sometimes need to know how a server control is rendered in HTML if you want to apply CSS formatting to it, and reviewing the source code is one way to find out.

Keep in mind that this HTML is generated automatically by ASP.NET, so you usually don't have to worry about it. You just develop the application by using Visual Studio, and the rest of the work is done for you. Sometimes, though, reviewing the source code can help you solve a debugging problem.