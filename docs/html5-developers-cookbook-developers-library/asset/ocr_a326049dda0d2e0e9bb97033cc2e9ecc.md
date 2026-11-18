data along with the title and URL, you can call the replaceState when the page loads with the same title, URL, and your additional state data for storage in the history entry. This will in essence overwrite the current entry with the same page information and your additional data. Once a page has been loaded, a user could refine search results as an example, and after each refinement, you could replace the settings stored with the replaceState method.

This recipe uses replaceState to demonstrate how the page does not reload but changes the state of the current history entry. After the page loads, the user is able to click a button that replaces the current state, which is the key “page” and value idxCounter with an updated counter. The counter simply increments each time the state is replaced. To construct the page in Listing 9.4, follow these steps:

+   1. Create a blank HTML page with an empty div for stateInfo. This will be used to see what you are setting each time.
+   2. Add a button that, when clicked, launches a JavaScript function called nextState.
+   3. Insert the nextState function with a history replaceState:
+   history.replaceState({page: idxCounter}, "page " +idxCounter, "page" +idxCounter);
+   4. Update the stateInfo div, in the nextState showing you that replaceState has been performed, and increment the idxCounter count.

# Listing 9.4 Replacing the Current State

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>Page</title>
</script>
var idxCounter = 1; // counter to keep track of page state

// initialize the button handler
function init() {
// Attach the click button handler
var btnNextState = document.getElementById('btnNextState');
btnNextState.addEventListener('click',nextState,false);
}

// our replaceState wrapper function
function nextState() {
// replace the current page with the next one
history.replaceState(page: idxCounter), 'page '+idxCounter, 'page'+ idxCounter);
```