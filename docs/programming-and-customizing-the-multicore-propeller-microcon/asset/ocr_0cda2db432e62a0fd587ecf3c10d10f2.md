chip. The corresponding terminal object that the Propeller application code uses has all the same functionality as conduit, but it also supports terminal communication, and even includes familiar method calls like Char, CharIn, Dec, DecIn, and more from the Parallax Serial Terminal object. In general, additional changes that have to be made for debugging with ViewPort's terminal object include:

+   Replace the conduit object declaration with a terminal object declaration.

```
vp : "terminal" ' ViewPort conduit object
```

+   Add two longs for sending characters to, and receiving characters from, the terminal immediately before the contiguous list of long variables.

```
long vptx, vprx
long minutes, seconds, milliseconds, count
```

+   Add a config method call with a string that configures the terminal.

```
vp.config(String("start:terminal::terminal:"))
```

+   Update your vp.config and vp.share calls to include the transmit and receive variables that were added to the variable declarations in a previous step.

```
vp.config(String("var: vptx, vprx,minutes,seconds,milliseconds,count"))
vp.share(@vptx, @count)
```

Test Timestep Object with ViewPort Events.spin incorporates those changes into the test program, along with some code that waits to receive a character from ViewPort's Terminal. The Test Timestep... object's Go method's repeat loop checks repeatedly for a character in the terminal object's input buffer. When the RxCheck method returns something other than -1, it indicates that there's a character waiting in the buffer, which in turn indicates that a character was typed into ViewPort's Terminal. The Test Timestep... object waits for this event with if vRxCheck -> -1. When the event occurs, code in the if statement block clears the input buffer by calling vp.RxFlush, and then it gets a timestamp from the Timestep object. Next, if count++ == 10 compares the count variable to 10 and then post-increments it. If the count variable is equal to 10, code in the nested if block calls the Alarm method. The Alarm method sends the string "Alarm!" to the terminal. While the actual event might be triggered by a sensor and the alarm might be a signal to a speaker, this application is useful for prototyping. For example, if the sensor sample is still on its way in the mail, you can still make progress and have application code under way before the sensor arrives.

```
" Test Timestamp Object with ViewPort Events.spin
" Use ViewPort to get events from the keyboard and test to make sure
" the alarm occurs after eleventh event.
```