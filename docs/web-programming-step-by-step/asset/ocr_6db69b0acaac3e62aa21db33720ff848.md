If you were to browse to a file and submit the form, you'd notice that the destination web application params.php had received the file and displayed its contents as output. Later in this chapter we'll learn how to write server-side code that interacts with uploaded files.

A security-related quirk about file uploads is that unlike most uses of the input tag, you aren't allowed to specify a value attribute on an input with a type of file. This is for security purposes; if an initial value for the filename were allowed, a malicious web page could use it to specify the name of a sensitive personal file on your disk, then automatically submit the form. The attacker would have your sensitive data without your permission!

In HTML5 there is a new attribute especially for file input fields called accept that allows you to constrain what type of data the form should allow the user to submit. The accept attribute's value should be a string representing one or more MIME types (see Chapter 1) for types of data you want to allow. For example, if you prefer for the user to upload only JPG/G image files and not other types of data such as text files or music files or other image formats, you could specify the following attribute on your input tag:

```
<input type="file" name="pic" size="60" accept="image/jpeg" />
```

You can allow more than one format separated by a pipe character, |, such as "image/jpeg|image/gif". You can specify a wildcard such as "image/*" to allow any image MIME type.

As of this writing, support for the accept attribute is fairly weak in current web browsers. Most browsers ignore it or don't enforce it very well. Some browsers use it to limit what kind of files appear in the Browse dialog box that pops up when selecting the file to upload. It can be a useful attribute to use but should probably not be relied upon to rigidly constrain what data is uploaded.

# Self-Check

+   10. What is the properly encoded URL to fetch the page params.php with a query parameter title with value Math & Science Basics and a parameter equation with value 1 + 1 = 2? (You may need to consult the URL-encoding reference at the end of this chapter to figure out the answer.)
+   11. How is a hidden input parameter different from a normal text box? Why not just use a text box instead of a hidden input parameter, so that the user can see and change the parameter's value if so desired?
+   12. What are the major differences between a GET and POST request? How do you know when to use each one?
+   13. Is a GET or a POST more appropriate for each of the following form requests?
+      o a search query to Google
+      o a product purchase from Amazon.com
+      o submitting your vegan meal preference to an airline
+      o asking the latest value of your house on Zillow.com
+      o writing a comment on a YouTube video