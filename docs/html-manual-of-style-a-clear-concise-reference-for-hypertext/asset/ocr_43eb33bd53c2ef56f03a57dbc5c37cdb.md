form-to-email CGI script. Search the Web for “formmail.cgi” to find a copy you can upload to your server if there isn’t one there already Be sure to read the instructions in the README file to learn how to prevent your script from being used by spammers.

![](bbox=[0.33, 0.303, 0.668, 0.58])

Figure 2.26: Input form with input text fields, radio buttons, and checkboxes

The select element provides a method of creating single- and multiple-choice inputs. As with radio buttons and checkboxes, the user is presented with a collection of predefined choices. However, the select element is represented on the web page as a single, compact form control. The select element is a container with one or more option elements as its only permitted child elements. For example, the “gender” question in Example 2.26 could be presented as a select element with the following code:

```
<p>Gender:
<select name="sex">
    <option value="male">Male</option>
    <option value="female">Female</option>
    <option value="other">Other</option>
</select></p>
```