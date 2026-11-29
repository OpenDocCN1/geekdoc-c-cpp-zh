# 11.1.4 Form Events

There are several JavaScript events related to forms and form controls, shown in Table 11.10. The main purpose of handling form events is to detect when the user is about to submit a form and perform some important action before the form data is sent to the server. For example, you might want to reformat the information the user typed before sending it, to remove unwanted characters or correct spelling and capitalization. Another use is to abort the submitting of a form if the data typed into the page is invalid.

| Event Name | Occurs When... |
| :--- | :--- |
| change | the value of a control (e.g., select box) changes |
| reset | the form is being reset |
| submit | the form is being submitted |

Table 11.10 Form events

You attach the submit or reset event handlers to the form itself, not to any particular control inside the form.

You may wonder why these events exist when we already have the click event. Why not just listen for clicks on the specific form controls of interest? The answer is that a form can have more than one way to submit itself, such as multiple submit buttons or by pressing Enter on a text box. Using a submit event handler makes sure that no matter how the user attempts to submit the data, our code will catch the event and respond accordingly.

# Example Program: Valid ZIP Code Revisited

Let's revisit our previous example with the ZIP code box. We already wrote code to ensure that only digits are typed into the box. And the user is prevented from typing too many digits because the maxlength attribute of the text box element is set to 5. But what if the user types too few characters? Let's block the form from being submitted by handling its submit event. If not enough digits are typed, we'll stop the form submit, light up the input box in red, and show a text error message.

Example 11.17 shows the revised HTML code for the form. We have given the form element an id so that we can access it in our JavaScript code, and we have inserted a submit button and an initially empty span called ziperror where we'll insert any error messages that we want to show to the user.

```
<form id="zipform" action="http://webster.cs.washington.edu/params.php"
method="get">
ZIP code:
<input id="zip" type="text" size="5" maxlength="5" />
<span id="ziperror"></span> <br />
<input type="submit" />
</form>
```

![](bbox=[0.047, 0.805, 0.195, 0.853])

Example 11.17 ZIP code revised HTML code

When the ZIP code is invalid and the user tries to submit, we want it to light up in red with yellow text. In Example 11.18 we define a CSS class for bad form data that contains these style properties. Later in our JavaScript code we'll attach that class to the zip text box if necessary.