When the web page appears as shown in Figure 41-14, note that the two render times shown are the same.

Click the Calculate button to display prime numbers less than or equal to 2500. Unless you are running on a slow machine, this should be almost instantaneous. Note that the render times are now different — only the one in the UpdatePanel has changed.

Finally, add some zeros to the maximum value to introduce a processing delay (about three more should be enough on a fast PC) and click the Calculate button again. This time, before the result is displayed, note that the UpdateProgress control displays a partially transparent feedback message, as shown in Figure 41-15.

![](bbox=[0.47, 0.08, 0.88, 0.26])

# FIGURE 41-14

![](bbox=[0.09, 0.36, 0.75, 0.74])

# FIGURE 41-15

While the application updates, the page remains responsive. You can, for example, scroll through the page.

> Note that when the update completes, the scroll position of the browser is set to the point it was at before you clicked Calculate. In most cases, when partial-page updates are quick to execute, this is great for usability.

Close the browser to return to Visual Studio.