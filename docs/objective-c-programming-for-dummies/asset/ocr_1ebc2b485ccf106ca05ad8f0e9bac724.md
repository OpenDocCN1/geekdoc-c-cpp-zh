+   14. Click Next to let Xcode generate a preview of changes.

Xcode then displays a panel for you to review the pieces of your code — in this case, within NonARCClass.m — that Xcode needs to change to bring your code into harmony with ARC. Figure 13-7 shows the changes — with the After Conversion view on the left, and the Before Conversion view on the right — and you can see that Xcode is going to remove all the code that uses release or retain, as well as the entire dealloc method.

+   15. Click Save to have Xcode make the changes.

![](bbox=[0.16, 0.31, 0.8, 0.67])

Xcode may ask whether you want to take a “snapshot” of your project before it performs the conversion, which can be useful to ensure that you have a backup before making a major change. For now, just click the Disable button if Xcode does ask.

Those are the steps you follow to convert older, non-ARC code to use ARC. Of course, this was a simple project with only a few retains and releases; a larger project with more modules may prove more challenging to resolve. But you now know that Xcode can handle taking older projects and moving them to use the more-reliable and easier-to-understand Automatic Reference Counting.