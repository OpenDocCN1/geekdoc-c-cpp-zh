We must also make it so that if the user clicks on the square that is already on top, the square will be deleted from the page. We can detect if a square is already on the top of all the others by checking its zIndex property to see if it is equal to the max z value set so far. To remove a square from the page, we must contact its parent node and tell it to remove that square as a child. Since the square refers to itself as this in the onclick handler, the code to remove it is the following:

```
this.parentNode.removeChild(this); // remove square
```

Example 9.54 shows the complete modified squareClick handler code, along with the page's appearance as a square is clicked once and then a second time.

```
// Called when a square is clicked; moves it to the top or removes it.
function squareClick() {
    var oldZ = parseInt(this.style.zIndex);
    if (oldZ == maxZ) {
        this.parentNode.removeChild(this); // square is on top; remove it
    } else {
        maxZ++;
        this.style.zIndex = maxZ;
    }
}
```

![](bbox=[0.07, 0.38, 0.93, 0.68])

# Example 9.54 Clickable squares code

As we are finishing up our code, we will apply the Module pattern described earlier in this chapter to avoid introducing any global symbols. As another good coding practice, we will insert a "use strict" declaration at the top of our code to enable strict syntax checking in supported browsers as described in the previous chapter. The strict declaration can go inside of our anonymous wrapper function so that the strictness applies only to our code.

# 9.4.5 Final File Contents

After all of the changes in the preceding sections, the complete code for coloredSquares.js is shown in Example 9.55. The HTML/CSS did not change from its initial version, so it is not shown.