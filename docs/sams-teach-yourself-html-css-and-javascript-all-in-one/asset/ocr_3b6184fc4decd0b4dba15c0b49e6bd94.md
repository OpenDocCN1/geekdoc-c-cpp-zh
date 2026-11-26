+   - Use a separate JavaScript file for all scripts. This is the best way to guarantee that the browser will ignore your script completely if it does not have JavaScript support.
+   - Use feature sensing whenever your script tries to use the newer DOM features, such as `document.getElementById()`.
+   - Test your pages with your browser's JavaScript support turned off. Make sure nothing looks strange and make sure you can still navigate the site.

**TIP** The developer's toolbars for Firefox and Internet Explorer include a convenient way to turn off JavaScript for testing.

# # TRY IT YOURSELF Creating an Unobtrusive Script

As an example of unobtrusive scripting, you can create a script that adds functionality to a page with JavaScript without compromising its performance in older browsers. In this example, you will create a script that creates graphic check boxes as an alternative to regular check boxes.

Let's start with the final result: Figure 21.3 shows this example as it appears in Firefox. The first check box is an ordinary HTML one, and the second is a graphic check box managed by JavaScript.

![](bbox=[0.113, 0.483, 0.513, 0.753])

**FIGURE 21.3** The graphic check box example in action, with the graphical check box checked.

The graphic check box is just a larger graphic that you can click on to display the checked or unchecked version of the graphic. Although this could just be a simple JavaScript simulation that acts like a check box, it's a bit more sophisticated. Take a look at the HTML for this example in Listing 21.2.