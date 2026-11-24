# FEEDBACK: WHAT A USEFUL THING!

Feedback occurs when you route the output of a system back into the inputs of a system as a loop. Sounds complicated? It can be, but the basics are simple. Say you publish an article and ask for comments. People supply comments (hopefully nice ones) and you change the article based on some of those comments. That is feedback!

You use feedback in electrical circuits to achieve a better and more accurate positioning of a servo motor, for example. By reading an encoder on the shaft of the servo (an encoder gives you an electrical signal proportional to the position of the shaft), your software can tweak the PWM duty cycle to get to a more accurate position depending on the feedback.

There are two types of feedback: negative and positive feedback. In our example above, we think of positive feedback as being good comments or at least constructive criticism on our article, whereas negative feedback is just comments telling us how bad the article is.

However, in electronics, you tend to like negative feedback and not like positive feedback, at least in general. Negative feedback is what we use to get closer to the position on the shaft we want to be at, for example. Positive feedback tends to make differences get larger. Ever hear a speaker wail when you put a microphone too close the speaker? That’s positive feedback.

Here is the parts list:

+   >> Pi2Grover Grove interface board: Try store.switchdoc.com or amazon.com.

+   >> 28BYJ-48 ULN2003 5 V stepper motor: Look for these at eBay.com or https://amzn.to/2BuNDV1. These are inexpensive, so you may end up buying five for $12. Make sure you get the ones with the driver boards (such as the ones at the preceding Amazon link).

+   >> A package of Grove female patch cables, Grove-connector-to-female-pins: Available at store.switchdoc.com or amazon.com.

The Pi2Grover has been described before in Chapters 1, 2, and 3 of this minibook.

The 28BYJ-48 stepper motor is a 5V stepper motor that has 5,625 x 1/64 degrees per step (approximately 0.822 degrees per step) and comes with a driver board