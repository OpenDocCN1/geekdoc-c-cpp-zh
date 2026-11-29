The code is protected against HTML DOM modifications like our past Firebug attack. But we can also manipulate the JavaScript state of the page. In the Firebug console, it’s easy to dynamically set the onsubmit handler of the form to be an undefined function, which will effectively disable the function that was going to validate the form’s input data. Figure 15.7 shows the Firebug session. With Firebug the attacker can successfully remove any and all client-side validation. After disabling the onsubmit handler, if we try to submit the form with invalid data, it will succeed. Therefore explicit validation is no safer than implicit when dealing with a knowledgeable attacker.

![](bbox=[0.08, 0.18, 0.9, 0.42])

Figure 15.7 Disabling an event handler in Firebug

Client-side validation is not worthless. Checking for valid data in the browser is often useful for stopping a user from submitting an invalid form, such as one where the user has left a field blank or typed an improperly formatted value. This saves the user from waiting for the form to be sent to the server and receiving an error page response. Client-side validation can lead to a much better usability and experience for the user.

Security Note
Do not rely on client-side validation.

But the most important lesson to take away from this section is that client-side validation should never be relied upon as the sole method to prevent the user from submitting whatever values they want. If an attacker wants to bypass it, they can always do so with ease.

# 15.3.2 Server-Side Validation

Server-side validation is the process of checking input parameters on the web server receiving the HTTP request after it has been sent by the browser. Any web application that performs non-trivial stateful interaction with the user must perform server-side validation in order to ensure that the user does not successfully submit malicious data.

# Performing Server-Side Validation in PHP

Let’s look at an example form and how it might be validated in PHP. Example 15.10 shows a form with three fields: a United States city, state, and postal ZIP code. The developer knows that states are abbreviated with two-letter codes such as CA for California, so this field is given a maxlength value of 2 (implicit client-side validation). Similarly, ZIP codes are typically five-digit numbers, so that field is given a maxlength of 5. As we’ve seen, it is still possible for an attacker to submit arbitrary values for these fields, even if implicit or explicit client-side validation is performed.