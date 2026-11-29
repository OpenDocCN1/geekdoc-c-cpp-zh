# 15.3 Validating Input Data

We've now seen an overview of various kinds of exploits an attacker may target, along with one particular attack (XSS) in detail. Many attacks involve submitting malicious or otherwise invalid input to the web server. To avoid such attacks it is very important to examine all data submitted to ensure that it is appropriate. _Validation_ is the process of ensuring that user-provided data meets certain expectations (it is complete, in the right format, falls within a min/max length range, etc). Validation can be performed at several places and in several ways, which we will examine in this section.

First we should think for a moment about what it means for data to be "valid" in the first place. The answer depends on the kind of data and its place in the web application. Examples of constraints that your application might want to enforce upon a particular piece of data might include:

+   - Preventing blank values (such as a blank email address)
+   - Ensuring the type of a value (such as a integer, real number, currency, phone number, Social Security number, postal address, email address, date, credit card number, URL, ...)
+   - Ensuring the format and range of a value (e.g., a ZIP code must be a 5-digit integer)
+   - Ensuring that certain combinations of values fit together properly (for example, the user types their email address twice for confirmation, and the two must match)

Enforcing these kinds of constraints can be done in the user's browser and/or on your web server. Next we'll explore the pros and cons of both approaches. In short, server-side validation is a more secure and important technique to use, though both approaches are useful.

# 15.3.1 Client-Side Validation

Client-side validation is the process of verifying data in the user's browser before it sends data to the server. Validation is useful in many ways, and in fact is a useful tool in building secure web applications. Client-side validation, however, has some often-overlooked security pitfalls.

# Implicit Validation

Implicit validation Restriction on submitted form data that is done automatically by the web browser by presenting a limited set of valid options to the user.

There are two major forms of client-side validation seen on the web: implicit and explicit. Implicit validation is implemented by having the user's web browser automatically enforce certain limitations. As we'll see in this section, implicit validation is helpful but insufficient for completely protecting our web applications and servers from various kinds of attacks. Consider the form shown in Example 15.8. The user's browser is requesting

will contain either "one", "two", or "three", and non-security minded web developers will often assume this is indeed the case. Other mechanisms used for implicit validation include hidden form fields, input elements with a maxlength property, radio buttons, and checkboxes.

```
<form id="exampleform" action="processform.php" method="post">
    <select id="items" name="items">
        <option value="one">One</option>
        <option value="two">Two</option>
        <option value="three">Three</option>
    </select>
</form>
```

Example 15.8 Implicit client-side validation in HTML form