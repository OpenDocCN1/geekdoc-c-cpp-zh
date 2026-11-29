
Most browsers treat GET and POST requests in slightly different ways. Browsers assume that a GET request is simply asking the server for some information, and that the request could be repeated if necessary without any negative side effects. A POST request, however, might be more sensitive operation, such as submitting an order to be purchased from an online store. If the user accidentally made the POST request twice (such as by pressing the Submit button twice, or by refreshing the page in the browser after it was submitted), the order might be made twice. To avoid such situations, most browsers prompt the user before re-sending POST requests. For example, Figure 6.4 shows the dialog box that pops up when you try to repeat a POST request in Firefox 3.

![](img/b9238616310716971170a44e5b96fc70_247_0.png)

### Figure 6.4 Resubmitting a POST request in Firefox 3

Because GET requests are slightly simpler to understand, we've been using them in the forms in this chapter so far. But really, many of the forms shown previously in this chapter actually should have used POST requests, since they involve submitting data such as meal preferences to the server, which presumably would save the data into a master list. We chose to use GET requests instead so you could see the parameters being passed more easily, but if this were being used on a real web site, POST would have been better.

It's simple to modify a form to use a POST request. To do so, add a method attribute to the form tag with a value of "post". (The attribute values must be lowercase to be considered valid HTML.) You can also use a method value of "get" for GET requests, but it isn't necessary to do so since GET is the default.

```
<form action="http://www.webstepbook.com/params.php" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
<label>Meat:
<input type="checkbox" name="meat" checked="checked" />
</label> <br />
<input type="hidden" name="organization" value="ScumCo" />
<input type="submit" value="Submit Meal Preferences" />
</fieldset>
</form>
```

### Example 6.24 Form that uses a POST request

Example 6.24 shows a form that uses a POST request. (Its output is not shown because using a POST request looks no different on the page than using a GET request.) If you were to submit its form, the URL you'd see in the browser's address bar would not contain any query parameter information, but nonetheless the parameters will be transferred to the server. For example, if you type in a name of Jane, a meal of pizza, check the Meat box, and click the Submit button, the browser would make a request to the following URL: However, if you were to read the output on the resulting page, you'd see that the page did in fact receive all the parameter names/values that were typed. Later in this chapter we'll learn how server-side programs interact with the query parameters that are sent to them.

When you're creating forms of your own, you should generally choose between GET and POST based on the original meanings of these request types. That is, if you're simply asking the server for some information that requires parameters (such as requesting an article or viewing a particular page of photos from a gallery), a GET request is better. But if you're submitting new data to be saved by the server, POST is the appropriate choice. For example, in our very first form in this chapter that searched Google, GET was the right choice, since we were retrieving information (search results) from Google. But in the forms that submit meal preferences or credit card information, presumably that information is meant to be saved by the server, so it should be sent as a POST.

## 6.3.4 Uploading Files

| Element | input |
| :--- | :--- |
| Description | File upload (inline) |
| Syntax | `<input type="file" name="parameter" attributes />` |

A form can also contain a control that allows a user to select a file to be uploaded to the web server. To do this, use an input element with a type of "file". The element should have a name attribute as with other query parameters. The single input tag will cause both a text field and a Browse button to appear on the page. You can also supply a size attribute to control the width in characters of the text field.

To upload files properly, you must also set two attribute values on the form tag itself. The first is that the form's method must be "post"; a GET request wouldn't make sense, since it would be impossible to squish a file into a request URL. The second attribute that must be set on the form tag is a new one named enctype. Its value should be set to "multipart/form-data". This parameter tells the browser in what way to encode the pieces of data of the form; we're specifying that the form contains multiple types of data (normal query parameters, and a file to be uploaded). Example 6.25 demonstrates a form with a file upload control.

```
<form action="http://www.webstepbook.com/params.php"
enctype="multipart/form-data" method="post">
<fieldset>
<label>Name: <input type="text" name="name" /></label> <br />
<label>Meal: <input type="text" name="meal" /></label> <br />
Your picture:
<input type="file" name="pic" size="60" /> <br />
<input type="submit" value="Submit Preferences" />
</fieldset>
</form>
```

![](img/b9238616310716971170a44e5b96fc70_248_0.png)

### Example 6.25 File upload

If you were to browse to a file and submit the form, you'd notice that the destination web application params.php had received the file and displayed its contents as output. Later in this chapter we'll learn how to write server-side code that interacts with uploaded files.

A security-related quirk about file uploads is that unlike most uses of the input tag, you aren't allowed to specify a value attribute on an input with a type of file. This is for security purposes; if an initial value for the filename were allowed, a malicious web page could use it to specify the name of a sensitive personal file on your disk, then automatically submit the form. The attacker would have your sensitive data without your permission!

In HTML5 there is a new attribute especially for file input fields called accept that allows you to constrain what type of data the form should allow the user to submit. The accept attribute's value should be a string representing one or more MIME types (see Chapter 1) for types of data you want to allow. For example, if you prefer for the user to upload only JPG/G image files and not other types of data such as text files or music files or other image formats, you could specify the following attribute on your input tag:

```
<input type="file" name="pic" size="60" accept="image/jpeg" />
```

You can allow more than one format separated by a pipe character, |, such as "image/jpeg|image/gif". You can specify a wildcard such as "image/*" to allow any image MIME type.

As of this writing, support for the accept attribute is fairly weak in current web browsers. Most browsers ignore it or don't enforce it very well. Some browsers use it to limit what kind of files appear in the Browse dialog box that pops up when selecting the file to upload. It can be a useful attribute to use but should probably not be relied upon to rigidly constrain what data is uploaded.

## Self-Check

- 10. What is the properly encoded URL to fetch the page params.php with a query parameter title with value Math & Science Basics and a parameter equation with value 1 + 1 = 2? (You may need to consult the URL-encoding reference at the end of this chapter to figure out the answer.)
- 11. How is a hidden input parameter different from a normal text box? Why not just use a text box instead of a hidden input parameter, so that the user can see and change the parameter's value if so desired?
- 12. What are the major differences between a GET and POST request? How do you know when to use each one?
- 13. Is a GET or a POST more appropriate for each of the following form requests?
  - a search query to Google
  - a product purchase from Amazon.com
  - submitting your vegan meal preference to an airline
  - asking the latest value of your house on Zillow.com
  - writing a comment on a YouTube video
