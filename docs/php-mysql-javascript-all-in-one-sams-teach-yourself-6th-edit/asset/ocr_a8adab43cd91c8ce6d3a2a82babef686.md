Before you learn the HTML elements that are used to make your own forms, you should at least conceptually understand how the information from those forms makes its way back to you. The actual behind-the-scenes (the server-side or back-end) process requires knowledge of at least one programming language—or at least the ability to follow specific instructions when using someone else’s server-side script to handle the form input.

Forms include a button the user can click to submit the forms; that button can be an image that you create yourself or a standard HTML form button that is created when a form <input> element is created and given a type value of submit. When someone clicks a form-submission button, all the information typed in the form is sent to a URL that you specify in the action attribute of the <form> element. That URL should point to a specific script that will process your form, sending the form contents via email or performing another step in an interactive process (such as requesting results from a search engine or placing items in an online shopping cart).

When you start thinking about doing more with form content than simply emailing results to yourself, you need additional technical knowledge. For example, if you want to create an online store that accepts credit cards and processes transactions, there are some well-established practices for doing so, all geared toward ensuring the security of your customers’ data. That is not an operation you’ll want to enter into lightly.

# Creating a Form

Every form must begin with an opening <form> tag, which can be located anywhere in the body of the HTML document. The <form> tag typically has three attributes, name, method, and action, as shown here:

```
`<form name="my_form" method="post" action="myprocessingscript.php">`
```

The most common method is post, which sends the form entry results to the back-end script as a document. You could also use method="get", which submits the results as part of the URL query string instead. The action attribute specifies the address for sending the form data. You have two options here:

+   - You can type the location of a form-processing program or script on a web server, and the form data will then be sent to that program. This is by far the most common scenario.

+   - You can type mailto: followed by your email address, and the form data will be sent directly to you whenever someone fills out the form. However, this approach is completely dependent on the user’s computer being properly configured with an email client. People accessing your site from a public computer without an email client will be left out in the cold. Here’s an example:

```
`<form name="my_form" method="post" actions="mailto:me@mysite.com">`
```