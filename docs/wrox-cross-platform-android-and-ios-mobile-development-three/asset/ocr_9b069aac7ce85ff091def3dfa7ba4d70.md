A snippet of the HTML source from download WebView03 and the resulting output are shown in Figure 4-4.

![](bbox=[0.066, 0.099, 0.91, 0.307])

# FIGURE 4-4

There are some things that you still can't do with an HTML file. You might want to generate the HTML dynamically in your code or reference local files such as images and style sheets. To allow the UIWebView to find local files you need to pass in the basedirectory that all the file references are relative to.

> Any files (such as HTML and images) in your MonoTouch project that are marked as Build Action: Content will become part of your application bundle when deployed to the simulator or a device. You can discover the complete path (including the bundle name) using the static property NSBundle .MainBundle.BundlePath.
> 
> That location is useful for displaying data files embedded in your application; however, you should not save files within the application bundle. If your code saves user data to a file, you should use a different path such as Environment .GetFolderPath (Environment.SpecialFolder.Personal), which corresponds to the Documents folder — this data will be backed up by iTunes and won't be lost if the application is upgraded to a newer version.

The next example in the download — WebView04 — shows how to display dynamically generated HTML and reference local files in the HTML. The code does the following:

+   - Determines the application bundle location.
+   - Generates an HTML string in code (the complete HTML string has been truncated in the printed example shown).