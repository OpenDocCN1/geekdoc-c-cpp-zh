# How to apply themes and skins

When you use a theme, you can apply the theme to an entire application or to selected pages. You can also apply a skin to individual controls. The techniques for doing that are summarized in figure 10-6.

Usually you’ll apply a customization or style sheet theme to the entire application. To do that, you work with the theme or StyleSheetTheme attribute of the pages element in the web.config file.

However, you can also apply a theme to a single page at design time or runtime. To apply a theme at design time, you use the Theme or StyleSheetTheme attribute of the Page directive. To apply a customization theme at runtime, you use the Theme property of the Page object. To apply a style sheet theme at runtime, you override the page’s style sheet theme.

Note that the code that applies the customization theme at runtime must be executed before the HTML elements or ASP.NET controls are added to the page. Because these are added during the Init event, the theme is typically applied in the PreInit event handler for the page.

By contrast, the code for the changing the style sheet theme for a page at runtime doesn’t use the PreInit event of the page. Instead, you override the page’s StyleSheetTheme property to get and set the name of the theme. Then, when a page loads, it automatically calls the StyleSheetTheme property to set the style sheet theme.

In the example in this figure, the code that applies the theme at runtime uses a string for a theme that has been stored in the Session object. This is how you can change the theme for an application after the user has selected a theme and you’ve stored the name of the theme in the session object. Of course, if you want to store the selected theme for future sessions, you need to save it to a persistent data store like a database or a text file.

Earlier, you learned how to use the SkinID attribute to apply a named skin to a server control at design time. Now, this figure ends by reviewing how to do that and also showing how to use the SkinID property of a server control to apply a named skin at runtime. To do that, you can use the PreInit event of the page to make sure that this skin is applied before the control is added to the page. This works the same as it does for applying a customization theme to a page.