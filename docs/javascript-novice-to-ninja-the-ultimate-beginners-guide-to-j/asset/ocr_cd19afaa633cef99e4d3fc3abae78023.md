be processed, but we can use JavaScript to intercept the form before it's sent by adding a submit event listener. Add the following code to the main.js file:

```
const form = document.forms['search'];
form.addEventListener('submit', search, false);

function search() {
alert(' Form Submitted');
}
```

Now reload the page and click on the Submit button. You should see an alert dialog saying Form Submitted. After you click OK, the browser tries to load a nonexistent page (the URL should end in something similar to .../search?searchInput=hello). This is because when the event fired, our search() function was invoked, displaying the alert dialog. Then the form was submitted to the URL provided in the action attribute for processing, but in this case, the URL isn't a real URL, so it doesn't go anywhere. Back-end processing isn't covered in this book, so we'll keep this as a dummy URL and focus on using JavaScript to process the information instead.

We can actually stop the form from being submitted to that URL altogether by using the preventDefault() method that we saw in the last chapter. Add the following line to the search function:

```
function search(event) {
alert(' Form Submitted');
event.preventDefault();
}
```

Now reload search.html and try submitting the form. You'll see that the alert dialog still appears, but after you click OK, the form doesn't try to submit itself to the dummy URL.