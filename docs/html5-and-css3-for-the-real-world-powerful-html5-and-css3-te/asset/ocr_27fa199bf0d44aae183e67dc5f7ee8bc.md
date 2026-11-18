data created on that site using local storage. Another domain (say, google.com), does not have access to any of the data stored by html5isgreat.com. Likewise, html5isgreat.com has no access to any of the local storage data saved by google.com.

# Adding Web Storage to The HTML5 Herald

We can use Web Storage to add a Remember me on this computer checkbox to our registration page. This way, once the user has registered, future forms that may need filling out on the site would already have this information.

Let's define a function that grabs the value of the form's input elements for name and email address:

```
function saveData() {
 var name = document.getElementById("name").value;
 var email = document.getElementById("email").value;
 }
```

Here we're storing the value of the email and name form fields in variables called email and name respectively.

Once we have retrieved the values in the two input elements, our next step is to actually save these values to localStorage:

```
function saveData() {
 var name = document.getElementById("name").value;
 var email = document.getElementById("email").value;
 localStorage.setItem("name", name);
 localStorage.setItem("email", email);
 }
```

Let's also store the fact that the “Remember me” checkbox was checked, saving this information to local storage:

```
function saveData() {
 var name = document.getElementById("name").value;
 var email = document.getElementById("email").value;
 localStorage.setItem("name", name);
```