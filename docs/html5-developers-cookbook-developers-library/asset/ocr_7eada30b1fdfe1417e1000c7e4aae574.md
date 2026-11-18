check to employ a different method to implement the history or limit functionality for the user based on their current browser:

+   1. Create a blank HTML page with a div to show the current exhibit (exhibit).
+   2. Add a button that, when clicked, launches the JavaScript function nextExhibit.
+   3. Insert the nextExhibit function to execute the pushState method.
+   4. Add the pushState method call to add the context of the meerkat exhibit into the history:
+   history.pushState('Meerkat', 'Meerkat Exhibit', 'meerkats.html');
+   5. Update the element div to show the user they are at the meerkat exhibit:
+   document.getElementById('exhibit').innerHTML = "At the Meerkats.";

Listing 9.1 contains the entire page.

# Listing 9.1 pushState to Add Pages to History

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>9.1 At the Zoo</title>
</head>
<body>
<script>
// initialize the button handler
function init() {
  // attach the click button handler
  var btnNextExhibit = document.getElementById('btnNextExhibit');
  btnNextExhibit.addEventListener('click', nextExhibit, false);
}

function nextExhibit() {
  // Check to see if the history pushSh API is available
  if (typeof history.pushState == "undefined") {
    // Execute the pushState method
    history.pushState('Meerkat', 'Meerkat Exhibit', 'meerkats.html');
    document.getElementById('exhibit').innerHTML = "At the Meerkats."
  } else {
    // The History API is not available
    alert('The History API is not available in this browser.');
  }
}
}
```