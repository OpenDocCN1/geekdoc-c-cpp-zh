```
addEventListener( 'touchend', () => console.log('Touch 
 stopped');
```

The touchmove event occurs after a user has touched the screen then moves around without leaving. It will continue to occur as long as the user is still touching the screen, even if they leave the element to which the event listener is attached.

The touchenter event occurs when a user has already started touching the surface, but then passes over the element to which the event listener is attached.

The touchleave event occurs when the user is still touching the surface, but leaves the element to which the event listener is attached.

The touchcancel event occurs when a touch event is interrupted, such as a user's finger moving outside the document window, or too many fingers being used at once. A pop-up dialog will also cancel a touch event.

# What About Swiping?

There are no "swipe" events. These need to be created by using a combination of touchstart, touchmove, and touchleave events that monitor the distance and direction moved from start to finish of a touch event.

There were proposals for gesture events that may be supported in the future, but it seems they are not scheduled to be part of the specification anytime soon.

If you need to implement gestures, it's probably a good idea to use a library such as Hammer.js<sup>5</sup> or zingtouch<sup>6</sup> that makes events such as swipe, pinch and rotate easy to implement.

# Touch Event Properties

Because it's possible to touch a surface many times at once, touch event objects have a property called touches. This is a list of touch objects that represents all the touches taking place on that device. It has a length property that tells you

5. http://hammerjs.github.io/
6. https://zingchart.github.io/zingtouch/