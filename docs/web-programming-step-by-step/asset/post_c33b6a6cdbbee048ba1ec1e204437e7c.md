
anonymous function, we must do so in the same statement as it is being declared. The syntax for doing so is shown in Example 9.13. This trick is called the module pattern.

```
(function() {
 statements;
 })();
```

## Example 9.13 Syntax template for module pattern

Be mindful of all the various parentheses and braces here. The function's body is still surrounded by {} braces, but overall function declaration must also be enclosed in an extra set of parentheses. After and outside of these enclosing parentheses follows another set of () to indicate that we want to call the function that has just been declared. The literal meaning of this syntax is, "I want to declare the following anonymous function, and now I immediately want to call it."

Using the pattern on our previous example code produces the code shown in Example 9.14

```
(function() {
 // @ global symbols declared (module pattern)
 var a = 42;
 var b = "hi";
 function f() { alert(a + b); }
 })();
```

## Example 9.14 Using the module pattern

It is considered good practice to use the module pattern if you are writing code that is likely to be combined with other scripts or may be combined in the future.

### 9.1.3 The Keyword this

Attaching event handlers unobtrusively has another benefit we haven't discussed yet. When they're attached, the event handlers are bound to the element objects. This means that the handler function's code knows what element it is listening to and can refer to that object in its code. The keyword for referring to the element object is this.

this
A keyword that refers to the current object. In event handlers, refers to the element to which the handler was attached.

Suppose we want to write a page with a simple tip calculator. The user will type in a subtotal amount, then click one of three buttons to indicate a tip of 10%, 15%, or 18%. Upon clicking the button, the proper tip amount will be computed and shown on the page. Example 9.15 shows the relevant HTML code.

```
<h1>Tip Calculator</h1>

<div>
$<input id="subtotal" type="text" size="5" /> subtotal <br />
<button id="tenpercent">10%</button>
<button id="fifteenpercent">15%</button>
<button id="eighteenpercent">18%</button>
<span id="total"></span>
</div>
```

## Tip Calculator

![](img/b9238616310716971170a44e5b96fc70_363_0.png)

## Example 9.15 Tip calculator HTML code

Let's write the code to handle just the 10% tip button. We'll set up a window.onload handler to run when the tenpercent button is clicked. (We use a slightly abbreviated syntax to do this, calling document.getElementById and directly setting the .onclick property of the DOM object returned.) Example 9.16 shows the code. In the computeTip10 event handler function, we grab the subtotal amount from the page and parse it into a real number. Then we compute 10% of this amount and insert the result into the page in the span with id of total.

```
window.onload = function() {
 document.getElementById("tenpercent").onclick = computeTip10;
};

// Computes proper tip amount based on the subtotal and 10% tip.
function computeTip10() {
 var subtotal = parseFloat(document.getElementById("subtotal").value);
 var tipAmount = subtotal * 10 / 100.0;
 document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## Example 9.16 Tip calculator initial JavaScript code

As you can imagine, the code for a 15% and 18% tip looks almost identical to the 10% tip code. We don't want to redundantly copy the same code three times.

> **Common Error**
> Trying to attach event handler with parameters
> 
> Often new students misguidedly try to attach event handlers with parameters. For example, in this tip calculator program, students try to write a computeTip function that accepts a tip percentage as a parameter and call that function when attaching the event handlers. The code of Example 9.17 does not attach its event handlers properly.

```
// This does not work!
window.onload = function() {
    document.getElementById("tenpercent").onclick
        = computeTip(10);
    document.getElementById("fifteenpercent").onclick
        = computeTip(15);
    document.getElementById("eighteenpercent").onclick
        = computeTip(18);
};
```

## Example 9.17 Common error: Passing parameters when attaching event handler

The reason the code doesn't work is because event handlers cannot have parameters. When you write computeTip(10), you aren't attaching the computeTip function as an event handler to be executed later. You're calling the computeTip function, and whatever value it returns is attached as the onclick handler. The function returns nothing, so the onclick handler is set to undefined.

This isn't what we want; you'll probably get an error such as "subtotal is not defined" or "Tip: $NaN". This is because the computeTip function is being called immediately in the window.onload handler, not later when the button is clicked. So the DOM objects aren't properly set up yet.

The proper way to attach the same tip calculating behavior to each button is to take advantage of the this keyword. We can use the same event handler on all three buttons. First, we'll attach the same computeTip function to all three buttons in our window.onload handler:

```
window.onload = function() {
    document.getElementById("tenpercent").onclick = computeTip;
    document.getElementById("fifteenpercent").onclick = computeTip;
    document.getElementById("eighteenpercent").onclick = computeTip;
};
```

When we attach computeTip to each button, it makes it so that inside the code of computeTip, we can refer to the DOM object of the button that was clicked each time by the keyword this. We can find out the tip amount from this button by looking at the innerHTML in the button. The innerHTML text will be a string such as "10%" or "18%". If we call JavaScript's parseInt function on this string, it will strip the % sign and return the corresponding integer such as 10 or 18. Example 9.18 shows the code.

```
// Computes proper tip amount based on the subtotal and tip percentage.
function computeTip() {
    var subtotal = parseFloat(document.getElementById("subtotal").value);
    var tipPercent = parseInt(this.innerHTML);
    var tipAmount = subtotal * tipPercent / 100.0;
    document.getElementById("total").innerHTML = "Tip: $" + tipAmount;
}
```

## Example 9.18 Improved tip calculator event handler

Now we're able to reuse the same event handler to listen to three different elements, and it does the right thing for each one that is clicked.

In global code or regular functions (ones that have not been bound to any object or DOM element), the this reference refers to the overall browser window, the global window object. In general, referring to or assigning properties to the global object is discouraged. If your script is running in strict mode as described in the previous chapter, the this reference on unbound code will refer to null rather than to window for safety.

Sharing one event handler on many elements works only when you attach your event handlers unobtrusively in your JavaScript code. If your event handlers are attached "obtrusively" as attributes in your HTML, the code won't bind properly and the this keyword doesn't work as expected. In such code, this actually refers to the global window object, which probably isn't what you want. The reason is subtle and has to do with the concept of binding functions to objects. An obtrusive handler such as an onclick attribute technically wraps its code in an anonymous block that interferes with our desired function binding to the object. For a thorough explanation of this issue, consult the References section at the end of this chapter for a link to Quirksmode about the this keyword.

## Self-Check

- 1. What is unobtrusive JavaScript? Why is it poor style to use obtrusive JavaScript, and what are the key changes one makes to cause JavaScript code to become unobtrusive?
- 2. What are the six global JavaScript DOM objects, and what does each one represent?
- 3. What is a "user agent" string? Why is it poor form to examine browser names and user agent strings in JavaScript code and use their values to govern a program's behavior or features?
- 4. Describe the specific changes that must be made to the Hangman JavaScript code from the previous chapter's case study in order to make it use unobtrusive JavaScript.
- 5. What is an anonymous function, and how can it be useful in JavaScript code?
- 6. Suppose a page has the following HTML code containing four buttons representing football scoring options. When each button is clicked, the appropriate number of points is added to the player's total score. Describe a way to write the JavaScript code for this page, avoiding redundancy by using the this keyword.

```
<button id="touchdown">6 points (touchdown)</button>
<button id="fieldgoal">3 points (field goal)</button>
<button id="safety">2 points (safety/2-point conversion)</button>
<button id="extrapoint">1 point (extra point)</button>
<input id="total" type="text" value="0" />
```
