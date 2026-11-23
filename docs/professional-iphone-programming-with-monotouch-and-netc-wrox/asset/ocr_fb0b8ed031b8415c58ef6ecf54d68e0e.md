Figure 12-4 shows these two fields populated with data for English, Spanish, and French settings.

![](bbox=[0.1, 0.14, 0.52, 0.2])

# FIGURE 12-4

Now place some more labels and a segment control (with three segments) on the view.

Second, in FinishedLoading set the display properties using the LocalizedString as shown here:

```
HelloLabel.Text =
    NSBundle.MainBundle.LocalizedString("Hello", "A greeting");
GoodbyeLabel.Text =
    NSBundle.MainBundle.LocalizedString("Goodbye", "Say bye bye");
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("One", "Number one"), 0);
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("Two", "Number two"), 1);
Segments.SetTitle(
    NSBundle.MainBundle.LocalizedString("Three", "Number three"), 2);
```

The parameters for LocalizedString are:

+   > **key:** The string used to lookup the translation in the default .strings file (and is also used as the fallback display value). This string should _not_ contain extended ASCII characters such as accented letters (like é).

+   > **comment:** Comment describing the text to aid translators. It is useful to store this in the code where the string is used. The comment is not displayed in the application.

And the method works like this:

+   1. Look for a matching key in the language-specific directory’s default Localizable.strings file.

+   2. If no match is found, use the key passed to the LocalizedString method as the display text.

Because the operating system looks in multiple places and then defaults to the key string passed to the method, when the application is run without any .strings files it is still usable. Apple’s development documentation recommends always using displayable text as the key for this reason — if no suitable translation can be found, at least proper English will be displayed.

There are two more overloads of the LocalizedString method:

When three parameters are passed, they are:

+   > **key:** The string used to lookup a translation in the default .strings file.

+   > **value:** The fallback value to use if no translation is found in any .strings file. When this overload is used, the key is never displayed to the user. Extended ASCII (including accented characters like é) are allowed in this parameter.