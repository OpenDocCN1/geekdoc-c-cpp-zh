
<script src="main.js"></script>
</body>
</html>

This places a div on the page with an ID of 'square'.

Next, add the following styles.css:

```
#square {
margin: 100px;
width: 100px;
height: 100px;
background: #d16;
}
```

This will set the position, dimensions and color of the div. Now for the animation — add the following code to main.js:

```
const squareElement = document.getElementById('square');
let angle = 0;

setInterval( () => {
angle = (angle + 2) % 360;
squareElement.style.transform = `rotate(${angle}deg)`
}, 1000/60);
```

This code receives a reference to our square div, then sets a variable called angle to 0. We then use the setInterval() method to increase the value of angle by 2 (we also use the % operator so that it resets to 0 at 360), then set the transform CSS3 property to rotate that number of degrees. The second argument is 1000/60, which equates to a frame speed of 60 frames per second.

Open animation.html in your browser and you should see a rotating square, although it will probably be quite slow and not very smooth. This was the only way to achieve animation using JavaScript until the window.requestAnimationFrame() method was developed.

### requestAnimationFrame

This method of the window object works in much the same way as the window.setInterval() method, although it has a number of improvements to optimize its performance. These include making the most of the browser's built-in graphics-handling capabilities, and not running the animation when the tab is inactive, resulting in a much smoother performance. It's supported in all major browsers, including Internet Explorer from version 10 onwards. Change the code in main.js to the following:

```
const squareElement = document.getElementById('square');
let angle = 0;

function rotate() {
  angle = (angle + 2)%360;
  squareElement.style.transform = `rotate(${(angle)}deg)`;
  window.requestAnimationFrame(rotate);
}

const id = requestAnimationFrame(rotate);
```

This is similar to the earlier code, but this time we place the rotation code inside a function called rotate. The last line of this function uses the window.requestAnimationFrame() method and takes the rotate() function as an argument. This will then call the rotate() function recursively. The frame rate cannot be set using requestAnimationFrame(); it is usually 60 frames per second, although it's optimized for the device being used.

To start the animation, we need to call the requestAnimationFrame() method, giving the rotate() function as an argument. This will return a unique ID that can be employed to stop the animation using the window.cancelAnimationFrame() method:

```
cancelAnimationFrame(id);
```

Refresh the animation.html page and you should notice that the animation is much faster and smoother than before, as shown below.

![](img/e25e4472c1fc278a7ec6b680e8bc627d_366_0.png)

## 9-5. Animation in the browser

## Consider Using CSS Instead

The rotation animation example demonstrates how JavaScript can be used to perform animations in the browser. It could also be achieved using pure CSS animation with the following style rules in styles.css:

```
#square {
    margin: 100px;
    width: 100px;
    height: 100px;
    background: #cc0;
    animation: spin 4s linear infinite;
}

@keyframes spin { from { transform:rotate(0deg); } to { transform:rotate(3600deg); } }
```

In general, it is typically better to use CSS for any animation effects, although there may be times when JavaScript might be the better solution.

## Quiz Ninja Project

We're now going add a timer to give our quiz a beat the clock element. We'll do this using the window object's setInterval() method to add a time limit. First of all, we'll add an element to the HTML for the timer. Update the <header> inside the index.html file to include the extra <div> element with an id of timer:

```
<header>
    <h1>Quiz Ninja!</h1>
    <div id='timer'>Time:
        <strong>20</strong></div>
    <div id='score'>Score:
        <strong>0</strong></div>
</header>
```

We'll use this ID to add a reference to this element as a property of the view object in the main.js file:

```
timer: document.querySelector('#timer strong')
```

Next, we need to add the following code to the game.start() method:

```
this.secondsRemaining = 20;
this.timer = setInterval( this.countdown , 1000 );
```

This initializes a property of the game object called secondsRemaining to 20. It is used to measure, in seconds, how the game will last. The next line sets up an interval that calls a method called countdown() every second (1,000 milliseconds). This method needs adding to the game object:

```
countdown() {
  game.secondsRemaining--;
  view.render(view.timer, game.secondsRemaining);
  if(game.secondsRemaining < 0) {
    game.gameOver();
  }
}
```

This function decreases the secondsRemaining variable that we initialized earlier by 1 using the -- operator, then calls the view.render() method so the number of seconds remaining is displayed in the header. Last of all, we check to see if the time has fallen below zero and, if it has, we call the gameOver() function as time has run out!

Finally, we have to add a line at the end of the game.gameOver() method that will remove the interval when the game has finished, otherwise it will continue to keep counting down past zero! To stop this from happening, we place the following line of code anywhere inside the gameOver() function:

```
gameOver(){
  view.render(view.info, 'Game Over, you scored ${this.score} point${this.score === 1 ? 's' : ''}');
  view.teardown();
  clearInterval(this.timer);
}
```

Try playing the game now by opening index.html in a browser and see how you go with the added pressure of beating the clock.

You can see a live example on CodePen⁴.

## Chapter Summary

- The window object is the global object in a browser.
- Global variables are actually properties of the window object in a browser environment.
- alert, confirm(), and prompt() are all methods of the window object, and open dialogs that halt the execution of the program.
- The window.navigator object gives information about the user's browser and operating system, although it can be unreliable.
- The window.location object provides information about the URL of the current page.
- The window.history object keeps information about the pages that have been visited in the session.
- You can open, close, resize, and move windows (although, this doesn't mean you should!).
- The window.screen object provides information about the user's screen.
- document.write() is an archaic method of writing text to the document and should be avoided.
- Cookies can be used to store small pieces of information between requests using the `document.cookie` property.
- The `window.setTimeout()` method can be used to invoke a function after a set amount of time. It can be canceled using the `clearTimeout()` method.
- The `window.setInterval()` method can be used to repeatedly invoke a function. It can be stopped using the `clearInterval()` method.
- The `window.requestAnimationFrame()` method can be used to produce smooth and optimized animation by utilizing the browser's built-in graphics capabilities. It can be canceled using the `cancelAnimationFrame()` method.

In the next chapter, we'll be looking at how to handle errors and write tests in JavaScript.

## Chapter 10

## Testing and Debugging

Errors and bugs are a fact of life in programming — they will always be there. A ninja programmer will try to do everything to minimize errors occurring, and find ways to identify and deal with them quickly.

In this chapter, we'll cover the following topics:

- Errors, exceptions, and warnings
- The importance of testing and debugging
- Strict mode
- Debugging in the browser
- Error objects
- Throwing exceptions
- Exception handling
- Testing frameworks
- Our project — we'll add some log messages and tests to the Quiz Ninja application

## Errors, Exceptions, and Warnings

Errors are caused when something goes wrong in a program. They are usually caused by one of the following:

- System error — there's a problem with the system or external devices with which the program is interacting.
- Programmer error — the program contains incorrect syntax or faulty logic; it could even be as simple as a typo.
- User error — the user has entered data incorrectly, which the program is unable to handle.

As programmers, we often have little influence over how external systems work, so it can be difficult to fix the root cause of system errors. Despite this, we should still be aware of them and attempt to reduce their impact by working around any problems they cause. Programmer errors are our responsibility, so we must ensure they are minimized as much as possible and fixed promptly. We also should try to limit user errors by predicting any possible interactions that may throw an error, and ensure they are dealt with in a way that doesn't negatively affect the user experience. It might even be argued that user errors are in fact also programmer errors, because the program should be designed in a way that prevents the user from making the error.

## Exceptions

An exception is an error that produces a return value that can then be used by the program to deal with the error. For example, trying to call a method that is
