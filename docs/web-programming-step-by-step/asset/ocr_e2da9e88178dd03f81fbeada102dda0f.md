```
// Creates and adds a new square div to the page.
function addSquare() {
    var square = document.createElement("div");
    square.className = "square";
    square.style.left = parseInt(Math.random() * 650) + "px";
    square.style.top = parseInt(Math.random() * 250) + "px";
    square.style.backgroundColor = getRandomColor();

    var squareArea = document.getElementById("squarearea");
    squareArea.appendChild(square);
}
```

# Example 9.49 Function to add a square

The window.onload handler should of course call this function rather than repeating the same code. We'll also need to attach a click handler for the two buttons in our window.onload code. Example 9.50 shows the modifications to the code; the changeColors function is not yet written.

```
window.onload = function() {
    var add = document.getElementById("add");
    add.onclick = addSquare;
    var colors = document.getElementById("colors");
    colors.onclick = changeColors;

    // create several randomly positioned squares
    var squareCount = parseInt(Math.random() * 21) + 30;
    for (var i = 0; i < squareCount; i++) {
        addSquare();
    }
}
```

# Example 9.50 Refactored window.onload handler

Now that the Add Square button code is written, it's time to address the Change Colors button. When clicked, this button should give a new random color to each square on the page. We already wrote logic to assign random colors to squares using the getRandomColor function, so we'll need to fetch the DOM object for every square on the page and reapply that logic to each of them.

We can grab the DOM objects for all divs within the squarearea section of the page by calling the document.querySelectorAll method with an appropriate CSS selector string. Then we loop over those divs and apply a new background color to each. Example 9.51 shows this function's code.

```
// Gives a new randomly chosen color to every square on the page.
function changeColors() {
    var squares = document.querySelectorAll("#squarearea div");
    for (var i = 0; i < squares.length; i++) {
        squares[i].style.backgroundColor = getRandomColor();
    }
}
```

# Example 9.51 Function to recolor every square

Figure 9.8 shows the initial appearance of the page, the appearance after clicking the Add Square button several times, and the appearance after clicking the Change Colors button.