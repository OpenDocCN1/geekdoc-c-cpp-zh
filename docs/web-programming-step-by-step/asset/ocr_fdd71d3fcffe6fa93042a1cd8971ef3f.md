```
var MAX_VALUE = 20; // largest number that could be used in a problem
// Chooses two new random numbers for the next quiz problem.
function nextProblem() {
  $("num1").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("num2").innerHTML = parseInt(Math.random() * MAX_VALUE) + 1;
  $("guess").clear();
}
```

# Example 11.34 Creating a random problem

When the window loads, we should call this nextProblem function to set up the first multiplication problem. Rather than window.onload, we'll use Prototype's dom:loaded event for better responsiveness. Example 11.35 shows this code and the page's new appearance, now with a different random problem displayed each time you reload it.

```
// Sets up event handler for when the page loads (a la window.onload).
document.observe("dom:loaded", function() {
  nextProblem();
});
```

![](bbox=[0.15, 0.38, 0.85, 0.48])

# Example 11.35 Window load code and initial appearance

Now let's tackle the behavior for when the user makes a guess. We could attach an event handler to the keydown event of the text box, but the only key that interests us is when the user presses the Enter key after typing an answer. If that's all you want to handle, the better way is to attach a change handler to the input box, as shown in Example 11.36.

```
document.observe("dom:loaded", function() {
  nextProblem();
  $("guess").observe("change", guessChange);
});
```

```
// Called when player's guess changes. Checks whether guess is correct.
function guessChange(event) {
  ...
```

# Example 11.36 Listening to change event

To detect whether the player's guess is correct, we must grab the user's guess (the value of the guess text box) with the $F function and also grab the two numbers that we've previously chosen. We can check whether the guess is equal to the product of the two randomly chosen numbers. If so, we should give the player a point. Regardless of whether it is correct, we should increment the total number of problems shown so far, then move on to the next problem. The implementation is shown in Example 11.37, along with the page appearance after a few correct and incorrect guesses.