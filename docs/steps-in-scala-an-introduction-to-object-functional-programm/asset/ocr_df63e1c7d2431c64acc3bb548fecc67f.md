either the `init` or `start` method. However, there are cases where the two methods have different roles to play (for example, see Section 7.2).

Instead of presenting a simple applet, we have opted to present an applet that is a rewrite of the “jumping box” Java applet that comes with every version of the Java Development Kit (JDK). This way, readers with some experience in Java programming will be able to translate their applets easily in Scala, while readers with no familiarity with Java will see how to construct real applets. Figure 6.40 is a screenshot that shows this applet in action.

The “jumping box” applet implements a simple game where the user tries to hit with the mouse a square that moves on the panel. To make the game realistic, each user action is associated with a particular sound, while messages appear on the status bar (i.e., the bar that reads “HIT IT AGAIN! AGAIN!” at the bottom of the screenshot shown in Figure 6.40).

![](bbox=[0.255, 0.405, 0.745, 0.885])

Figure 6.40 The “jumping box” as a Scala applet.