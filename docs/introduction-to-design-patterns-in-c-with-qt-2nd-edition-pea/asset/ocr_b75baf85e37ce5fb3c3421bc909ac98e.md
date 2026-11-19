1 A timer event occurs every 2 seconds.

All of the GUI activity discussed so far was accomplished with events and event handlers. There is one more interesting feature of this example that we now discuss.

From the Tools menu you can select Show ObjectBrowser and see the widget in Figure 9.24.

![](bbox=[0.14, 0.27, 0.86, 0.65])

# FIGURE 9.24 QObjectBrowser Widget

QObjectBrowser is an open source debugging tool that gives a graphic display of properties, signals, and slots of a qobject tree during the execution of a program. One easy way to use it is by adding the QObjectBrowserAction directly to the QMainWindow’s menu.

We have included a slightly modified version of this tool in src/libs.

*Contributed by Jeremy Magland, you can follow the development of this utility from its initial posting and see some community suggestions and the author’s responses at http://tinyurl.com/2adeqpy.