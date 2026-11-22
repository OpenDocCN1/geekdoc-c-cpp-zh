# # FadeIn()

This plug-in is a simple front-end to the `Fade()` plug-in; it fades in an object that has been previously faded out, as can be seen in Figure 5-9.

# ## About the Plug-in

This plug-in will cause an object to fade over a period of time specified. It takes the following arguments:

+   - **id** An object, an object ID, or an array of objects and/or object IDs
+   - **msecs** The number of milliseconds the transition should take
+   - **interruptible** If set, the fade in can be interrupted; otherwise it cannot

# ## Variables, Arrays, and Functions

| Fade() | Plug-in to fade an object between two levels of opacity |
|---|---|

# ## How It Works

This plug-in calls the `Fade()` plug-in, but it requires fewer arguments. Because of the way `Fade()` works this plug-in also accepts an object, an object ID, or an array of objects and/or object IDs.

# ## How To Use It

You can use this plug-in in much the same way as the previous one: from within HTML or from a JavaScript section of code. The following example is a modified version of the

![](bbox=[0.22, 0.6, 0.78, 0.82])

FIGURE 5-9 The right-hand image has been faded in and the left one has been faded back out.