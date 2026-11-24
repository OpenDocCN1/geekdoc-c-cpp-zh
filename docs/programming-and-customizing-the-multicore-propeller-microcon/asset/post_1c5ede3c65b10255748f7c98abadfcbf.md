
```
PRI LED_Flash(Pin, Duration, Count)
(Flash led on PIN for Duration a total of Count times.
Duration is in 1/100th second units.)

Duration := clkfreq / 100 * Duration      'Calculate cycle duration
dira[16..23]~~                            'Set pins to output

repeat Count * 2                          'Loop Count * 2 times.
  outa[Pin]                               ' Toggle I/O pin
  waitcnt(Duration + cnt)                 ' Delay for some time
```

Tip: This source is from: PCMPROP/Chapter_02/Source/Flash_Stack_Test.spin.

Note that we carefully checked and modified the code in the temporary TestStack method so that:

- "Stack," in the Stk.Init statement, is the actual name of our reserved stack space for the LED_Flash method.
- "32," in the Stk.Init statement, is the actual number of longs we reserved for LED_Flash's stack space.
- The Start statement contains valid parameters to our Flash object's Start method.
- The waitcnt statement waits long enough for our LED_Flash method to be fully exercised (at least one iteration of its repeat loop).

## RUNNING THE STACK TEST

Now it's time to run the test. The Stack Length object outputs its result serially on the Propeller's programming port. To receive the information, you need a simple terminal application. As it so happens, the Propeller Tool installer includes one called Parallax Serial Terminal.

- Start the Parallax Serial Terminal software.
  - An icon for it may have been placed on your desktop during installation, or you may find it in your computer's Start → All Programs → Parallax Inc → Propeller Tool ... path.
  - A window should appear similar to Fig. 2-23.
- Select your Propeller's programming port from the Parallax Serial Terminal's Com Port field.
- Select 115200 from the Baud Rate field.
- Arrange the Parallax Serial Terminal and Propeller Tool windows so you can get to each one quickly with the mouse.
- Select the Propeller Tool software.

![](img/f49ac5502ff0e4268887508723e34748_62_0.png)

Transmit pane—type text here to transmit to the Propeller.

Receive pane—text from the Propeller appears here.

Control panel—set port, baud rate, and other communication attributes here.

**Figure 2-23** Parallax Serial Terminal: default display.

When you selected the Propeller Tool software, did you notice something happened with the Parallax Serial Terminal? The title bar (top of window) and the lower-right button (control panel) change to let you know the Parallax Serial Terminal has closed the serial port (see Fig. 2-24). This is important because it lets the Propeller Tool software open the port to download our application.

- Start the download of our modified Flash object and, during the download, click the Enable button of the Parallax Serial Terminal.

![](img/f49ac5502ff0e4268887508723e34748_62_1.png)

**Figure 2-24** Control panel of Parallax Serial Terminal: waiting for enable.

![](img/f49ac5502ff0e4268887508723e34748_63_0.png)

The stack test shows the resulting utilization; 9 longs.

**Figure 2-25** Stack utilization message from Propeller.

After our modified Flash object is downloaded, the Parallax Serial Terminal will open the serial port and wait for input. The pin 16 LED will flash, as expected, and a message will soon appear in the receive pane (see Fig. 2-25).

Now we know we only need to reserve 9 longs of space for the LED_Flash method's stack. We can adjust the stack size, remove the temporary code, and publish our object.

```
VAR
long Cog             'Holds ID of started cog
long Stack[9]        'Stack workspace for cog
.
.
.
```

## Propeller Objects and Resources

We encourage you to learn more about the Propeller. Besides reading the rest of this book and exploring outside resources we've shown you, study other developers' objects. Dozens are included with the Propeller Tool software, and hundreds more are in a central location called the Propeller Object Exchange—obex.parallax.com (see Fig. 2-26).

There's an active user forum full of Propeller users with ideas, questions, answers, and genuine motivation to share (see Fig. 2-27). Visit the Parallax Forums

![](img/f49ac5502ff0e4268887508723e34748_64_0.png)

The Propeller Object Exchange is where developers go to share their objects with others. It's free! You can quickly download, try out, experiment with, and learn from other Propeller objects.

![](img/f49ac5502ff0e4268887508723e34748_64_1.png)

Objects are organized by category for easy locating. Drill down through lists for more detail including user ratings and reviews.

![](img/f49ac5502ff0e4268887508723e34748_65_0.png)

The Propeller Forum is full of great ideas, enthusiastic supporters, and endless opportunities to learn.

**Figure 2-27** Parallax Propeller Forum.

at forums.parallax.com. The top threads contain links to many valuable Propeller resources.

More tips and examples can be found by joining a Propeller Webinar (a live web-based meeting) or viewing archived webinars at www.parallax.com/go/webinar (see Fig. 2-28). This is a way to connect to Parallax staff and get an inside look at how to use the multicore Propeller.

## Propeller Webinar Archives

This is a collection of audio/video recordings from past Propeller Webinars. These webinars were originally hosted with a participating audience that attended via their computer. For the benefit of all, we have provided the important parts of each webinar here so that anyone can review them at their leisure. If you have any questions, please visit our computer schedule for more details.

Viewing Tips: Many of these clips demonstrate computer screen captures at a resolution of 1280x1024 to demonstrate software, issues or techniques. For the best experience, they should be viewed on your monitor at a resolution of 1280x1024 (or higher) and a fast Internet connection. If you have a slower connection, they may need to be downloaded prior to viewing.

WMV Files (full resolution video)
View at full screen size (1280x1024) press 'f' in Windows Media Player.
View at half screen size (640x512) press 'Enter' in Windows Media Player.
View with Windows Media Player or VLC Media Player.

MP4 Files (full resolution video)
View at full screen size (1280x1024) press 'f' in VLC Media Player.
View at half screen size (640x512) press 'Enter' in VLC Media Player.
View with Quicktime, Windows Media Player or VLC Media Player.

| Clock Speed/Timing | Question / Topic | Date/Time | Duration | MPV | MP4 |
|---|---|---|---|---|---|
| | Configuration typical clock settings. Answered by Jeff Martin. | 02/13/08 Duration: 1:04 | 22:00 | 1:00 | zip4 |
| | How do you pass a cog? Answered by Chip Gracey. | 02/20/08 Duration: 0:42 | 16:00 | 1:00 | zip4 |
| | Multiple Propeller chips driven by the same clock? Answered by Chip Gracey. | 03/17/09 Duration: 9:00 | 11:00 | 1:00 | zip4 |
| | What is the projected speed of the Propeller 2? Answered by Chip Gracey. | 03/17/09 Duration: 0:22 | 09:00 | 0:58 | zip4 |
| | Propeller I/O instruction per clock cycle? Answered by Chip Gracey. | 03/17/09 Duration: 9:00 | 27:00 | 2:38 | zip4 |
| | What is the average speed of the Propeller 2's hardware multiply? Answered by Chip Gracey. | 03/17/09 Duration: 9:00 | 0:58 | 0:58 | zip4 |
| | Propeller I/O stability, clock switching, and granularity. Answered by Chip Gracey. | 03/17/09 Duration: 1:20 | 21:00 | 2:14 | zip4 |

Figure 2-28 Propeller Webinars (www.parallax.com/go/webinar).

## Summary

Together we built our own object that evolved into a building block other developers could use. Along the way, we learned about methods, I/O, loops, decisions, timing, and single-core versus multicore processing. The next chapter will build up your object debugging skills, and then you'll have the foundation you need to dive into the many fascinating projects that fill the remainder of this book.
