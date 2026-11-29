Indeed, JSON is so much cleaner and simpler than XML in these examples that it raises the question of why XML is used at all. One factor to keep in mind is that there are a large number of existing web services in use that already output their data as XML, and are not likely to change in the future, so it's important to know how to process XML in order to use those services. Also, while XML is a fairly universal data format, JSON's format is somewhat JavaScript-centric (despite the fact that can be used by other languages). The conveniences that arise when using JSON in JavaScript are not always present when using JSON with other language environments. JSON also lacks some more advanced features that are present in XML, such as the ability to easily validate XML data using schemas and DTDs. Both formats have their uses and are widely used on the web today.

# Self-Check

+   17. What is JSON? What are some similarities and differences between JSON and XML?
+   18. In what way does JSON represent data? Why is it represented in this way?
+   19. What JavaScript function converts JSON data into an equivalent JavaScript object? Why is this function better than the previous `eval` function for converting JSON data?
+   20. What is wrong with the following malformed JSON data? There are 5 total kinds of errors.

```
messages: {
  {
    time = 1:57,
    sender = Jessica Miller,
    body = "So do we have a title for the book yet?",
  },
  {
    time = 1:58,
    sender = Marty Stepp,
    body = "I was hoping we'd use one that is a pun on my name?",
  },
}
```

For the next two questions, suppose a service returns JSON data in the following format:

```
{
  "firstName": "Billy",
  "lastName": "Gates",
  "age" : 12,
  "address" : "1234 5th Street",
  "phoneNumbers": [ "888-555-1234", "888-555-5678" ]
}
```

+   21. If the above JSON data is stored in the variable `ajax.responseText`, write a line(s) of JavaScript code that would pop up the person's full name, Billy Gates, in an alert box.
+   22. If the above JSON data is stored in the variable `ajax.responseText`, write a line(s) of JavaScript code that would pop up information about both of the person's phone numbers in an alert box.