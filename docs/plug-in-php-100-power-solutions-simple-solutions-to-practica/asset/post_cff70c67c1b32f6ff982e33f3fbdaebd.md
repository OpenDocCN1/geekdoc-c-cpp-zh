
| Chain() | DeflateToggle() | FadeToggle() | Repeat() | While() |
|---|---|---|---|---|
| CallBack() | Fade() | Hide() | Show() | Zoom() |
| ChainThis() | FadeBetween() | HideToggle() | Slide() | ZoomDown() |
| Deflate() | FadeIn() | Pause() | SlideBetween() | ZoomRestore() |
| DeflateBetween() | FadeOut() | Inflate() | WaitKey() | ZoomToggle() |

Table 7-2 lists the plug-ins that can be called by another plug-in via a callback. You should not include any other plug-ins in calls in a chain sequence (unless you use the ChainThis() plug-in, discussed later), as they will not call up any remaining plug-ins in a chain, so a sequence may be interrupted. However, you can always include your own plug-ins in a chain if you place a call to NextInChain() after the final instruction has executed.

> **CAUTION** Never attempt to insert any of the Chain(), Repeat(), or While() plug-ins into a chain or you'll get "out of memory," recursion, and possibly other errors. These functions can only be used for creating chains that don't contain calls to themselves.

The NextInChain() and CallBack() plug-ins are generally not expected to be called directly, although you can do so using the information that follows.

## Variables, Arrays, and Functions

| j | Local variable to iterate through the calls array |
|---|---|
| CHAIN_CALLS | Global array in which chained plug-ins are stored prior to their execution. |
| push() | Function to push a value onto an array |
| pop() | Function to pop a value off an array |
| eval() | Function to evaluate a string as JavaScript code |

## How They Work

The Chain() plug-in takes the plug-ins stored in the calls array and pushes them all onto the global CHAIN_CALLS array. Because the last item pushed onto an array is always the

| ChainThis() | FadeIn() | Inflate() | ZoomDown() |
|---|---|---|---|
| Deflate() | FadeOut() | Show() | ZoomRestore() |
| DeflateBetween() | FadeToggle() | Slide() | ZoomToggle() |
| DeflateToggle() | Hide() | SlideBetween() | |
| Fade() | HideToggle() | WaitKey() | |
| FadeBetween() | Pause() | Zoom() |

first one out when using the JavaScript push() and pop() functions, they would all come out in the reverse order if the elements were pushed onto the array in the order they were encountered. Therefore, the calls array is traversed from end to start, pushing each element in turn onto CHAIN_CALLS, like this:

```javascript
function Chain(calls)
{
    for (var j = calls.length ; j > 0 ; --j)
        if (calls[j])
            CHAIN_CALLS.push(calls[j])

    NextInChain()
}
```

The first line is the one that iterates backward through the calls array. The second checks that there is something stored in that element and, if there is, the third pushes it onto the CHAIN_CALLS global array.

Finally, the NextInChain() plug-in (discussed next) is called to start executing the chain.

> **NOTE** The push() and pop() JavaScript functions create what is known as a LIFO stack, which stands for Last In First Out. With such a system the most recently pushed element is popped off first, and the first element pushed onto the stack is the last one popped off it. But in the case of the Chain() plug-in a FIFO (First In First Out) stack is required, which is achieved by pushing the contents of the calls array onto the stack in reverse order, so that the sequence in which the stack of calls is executed is the same as in the array originally passed to the Chain() plug-in.

## The NextInChain() Plug-In

The NextInChain() plug-in simply examines the global CHAIN_CALLS array and, if it has any chained calls left to run, pops the next one off and passes it to the CallBack() plug-in to execute it, like this:

```javascript
if (CHAIN_CALLS.length)
    CallBack(CHAIN_CALLS.pop())
```

## The CallBack() Plug-In

This plug-in allows you to attach a plug-in to be called after the current one finishes execution, like this:

```javascript
var insert = expr.lastIndexOf(')')
var left  = expr.substr(0, insert)
var right = expr.substring(insert)
var middle = "NextInChain()"

if (expr.substr(insert - 1, 1) != '(')
    middle = ', ' + middle

eval(left + middle + right)
```

This code works by passing the name of a plug-in to be called in the CB argument for a function call that supports it. It does this by taking the expression passed to it and then inserting the next call in the chain into this expression as its final argument.

To do this the string variables left, right and middle are first created, with left containing all the expression up to the insertion point, middle a string containing a reference to the 'NextInChain()' plug-in, and right the remainder of the expression after the insertion point. The reference to 'NextInChain()' uses single quotes within double quotes to ensure that when the string is evaluated, the single quoted string will be processed as a string, and not the result of calling the function named in the string.

Then, if the character immediately preceding the final ')' is not a ',' this means that the expression passed to CallBack() includes arguments, so the variable middle is a comma and space prepended to it, to act as a variable separator. Otherwise, it keeps its assigned value of 'NextInChain()'. Finally the three values of left, middle, and right are concatenated and passed to the eval() function.

When a plug-in is called up in this way it will notice that the CB argument is not empty and will therefore evaluate it. In this instance the NextInChain() plug-in will be called.

> NOTE The reason for passing the name of a function (or an expression) in CB this way, rather than simply having the plug-in just call NextInChain(), is to let you pass expressions of your own to be executed as a callback. To do this you place an expression (or function call) in a string and pass it in the CB argument to any plug-in that accepts it (listed in Table 7-1). Your expression will then be evaluated when the called plug-in completes.

## The ChainThis() Plug-in

This plug-in allows you to take a plug-in or function that is not chainable (which you can determine by checking Table 7-2) and then use it within a chain. The code is quite simple and looks like this:

```
eval(expr)
NextInChain()
```

For example, suppose that for one of the instructions in a chain you want to move an object using the following statement:

```
GoTo("myobject", x / 2, y + 100)
```

You can make this call chainable by turning it into a string using the InsVars() plug-in and ChainThis(), as follows:

```
string = InsVars("ChainThis('GoTo(\"myobject\", #1, #2)'", x / 2, y + 100)
```

The InsVars() plug-in makes it easy to insert variables into a string by using tokens such as #1 and #2 as place holders for them and passing the variables or expressions after the main string.

If you then pass the string string to Chain() (or Repeat() or While()) as one of the elements in a chain, the GoTo() call will be executed when its turn comes up, and the program flow will pass onto the next item in the chain (if any).

This technique only works well with functions that work procedurally from start to end in a single process. If you use Chain() on a function that does its job using events or interrupts, you will usually get very unexpected results.

> **NOTE** You may find with the InsVars() plug-in that you use up the main two levels of quotation marks, both double and single, and need a third level of quotation. This is easily accomplished by using the \ escape character before a quotation mark, like this: " or this: \'. In fact, you will see that the previous example statement uses this technique when passing the "myobject" ID to GoTo(), because the double quote has already been used for the outside of the string and the single quote is used for the substring being passed to CallBack().

## How To Use Them

To use the Chain() plug-in, you need to create an array of plug-in calls to be chained together, and each call must be assembled into a string before it is placed into the array. For example, assume you wish to add the following call to a chain:

```
FadeOut(myobject, 1000, 0)
```

To do so, you must first convert it to a string, like this:

```
string1 = 'FadeOut( ' + myobject + ', 1000, 0)';
```

Or, if you have a more complicated call, like this:

```
Slide('a', width / 2, height / 2 - 50, width / 2 -20, height / 2, 500, 0)
```

then it would need to be turned into a string, like this:

```
string2 = "Slide(" + "a " + ", " + width / 2 + ", " + height / 2 - 50 + ", " + width / 2 - 20 + ", " + "height / 2, 500, 0)"
```

Obviously this quickly gets very messy, so it's almost always much easier to make use of Plug-In 15, InsVars(), as in these two simpler versions of the preceding statements:

```
string1 = InsVars('FadeOut( '#1', 1000, 0)', myobject);
string2 = InsVars('Slide('#1', #2, #3, #4, #5, 500, 0',
ball, width / 2, height / 2 - 50, width / 2 -20, height / 2)
```

In these two lines the argument list has simply been placed at the end of the main string, with each value position replaced with a #1, #2, and so on, for each value to be inserted. The two strings can then be placed in a chain, and the first item in the chain started, using the following statement:

```
Chain(Array(string1, string2))
```

The first statement places the strings in an array which it then passes to the Chain() plug-in. Here's an example that uses these techniques to make a ball bounce around the browser:

```
<img id='ball' src='ball.png' />
```

```
<script>
```

```
window.onload = function()
```

