
- LocalizedString() method: Loads a localized string from a .strings file.
- PathForResource() method: Resolves a path to a localized image or other file type in a language-specific folder.

Figure 12-3 shows how the language-specific folders and .strings files are structured. The following sections describe how they work.

The .strings file format is a collection of key-value pairs that allows comments. An example of the “standard” format is shown in Listing 12-1 — notice the keys and values are quoted and the line is terminated with a semicolon. C-style comments are allowed in the file to provide directions or explanations to the translator, who should only edit the bolded text. Apple recommends saving these files in the UTF-16 encoding (although the UTF-8 encoding works).

![](img/8b5a616556444d23bb432b7d662a9d57_293_0.png)

## LISTING 12-1: .strings standard file format

```
/* comment to aid translation */
/* text to translate (key) = "translation (value)";
/* this text has a newline */
/* text with escaped\nnewline = "translation with escaped\nnewline";
/* this text has quotes */
/* text with escaped \"quotes\" = "translation with escaped \"quotes\"";
/* text with greater-than and less-than */
/* text with angles = "this text has < angle brackets >";
```

The .strings file may also use a Property List (.plist) format although it should still have the same .strings file extension. Listing 12-2 shows the same data in Property List XML format — note that different characters require “escaping” with this format: Quotes and newlines are allowed, but greater-than/less-than must be XML entity encoded. This type of file is saved with UTF-8 encoding (as specified in the XML).

## LISTING 12-2: strings file using XML plist format

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<!-- comment to aid translation -->
<key>text to translate (key)</key>
<string>translation (value)</string>
<key>this text has a newline</key>
<string>this text has escaped
newline</string>
<key>text with escaped quotes</key>
<string>translation with escaped
newline</string>
<!-- this text has quotes -->
<key>text with escaped "quotes"</key>
<string>translation with escaped "quotes"</string>
<!-- this text has greater and less than -->
<key>text with angles</key>
<string>this text has &lt; angle brackets &gt; </string>
</plist>
```

Most Apple-supplied examples use the standard format, however both formats work fine in MonoTouch/MonoDevelop. Remember when using the Property List Editor application to Save As the correct File Type (XML in this case).

> Apple's SDK Reference specifically states “In iPhone OS, the bundle interfaces do not take dialect or script information into account when looking for localized resources; only the language designator code is considered. Therefore if your project includes language-specific project directories with both a language and region designator, those directories are ignored.”
>
> This means you should create language-specific directories only for the two-character language codes (such as en, es, fr, ja, and so on). Whereas MacOS does support region-specific .lproj folders (such as fr-CA), the iPhone OS does not.

## Showing Translated Text

The first example in the chapter download — Localization01 — displays some simple strings in a different language depending on the user settings.

First add two labels to a new iPhone MonoTouch project's MainWindow and add the following two lines to set their Text property:

```
LocaleLabel.Text = NSLocale.CurrentLocale.LocaleIdentifier;
LanguageLabel.Text = NSLocale.PreferredLanguages[0];
```

These methods allow your code to retrieve the user's settings:

- NSLocale: Class that provides information about the current language and locale settings on the device.
- CurrentLocale: Provides information about the region that the user has selected. The LocaleIdentifier returns the code in the format discussed previously, such as en_US.
- PreferredLanguages: Provides a list of language codes in the order in which they will be searched. It is an array of two-letter language codes, with the first element reflecting the user's language choice.

Figure 12-4 shows these two fields populated with data for English, Spanish, and French settings.

![](img/8b5a616556444d23bb432b7d662a9d57_295_0.png)

## FIGURE 12-4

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

- > **key:** The string used to lookup the translation in the default .strings file (and is also used as the fallback display value). This string should _not_ contain extended ASCII characters such as accented letters (like é).
- > **comment:** Comment describing the text to aid translators. It is useful to store this in the code where the string is used. The comment is not displayed in the application.

And the method works like this:

- 1. Look for a matching key in the language-specific directory’s default Localizable.strings file.
- 2. If no match is found, use the key passed to the LocalizedString method as the display text.

Because the operating system looks in multiple places and then defaults to the key string passed to the method, when the application is run without any .strings files it is still usable. Apple’s development documentation recommends always using displayable text as the key for this reason — if no suitable translation can be found, at least proper English will be displayed.

There are two more overloads of the LocalizedString method:

When three parameters are passed, they are:

- > **key:** The string used to lookup a translation in the default .strings file.
- > **value:** The fallback value to use if no translation is found in any .strings file. When this overload is used, the key is never displayed to the user. Extended ASCII (including accented characters like é) are allowed in this parameter.

- > table: Allows you to specify a different .strings file to use or to pass an empty string to indicate this item is in the default Localizable.strings file. You should specify the filename without the .strings extension. For example, if you called

```
HelloLabel.Text =
NSBundle.MainBundle.LocalizedString("Hello", "Hi there", "More");
```

the operating system will search in More_strings instead of Localizable.strings for the translation of "Hello", and if nothing is found, "Hi there" will be displayed by HelloLabel. This enables you to create multiple smaller files to help manage your translations.

When four parameters are passed, they are:

- > key: The string used to lookup a translation in the default .strings file.
- > value: The fallback value to use if no translation is found in any .strings file. When this overload is used, the key is never displayed to the user. Extended ASCII (including accented characters like é) are allowed in this parameter.
- > table: Allows you to specify a different .strings file to use. You should specify the filename without the .strings extension.
- > comment: Comment describing the text to aid translators.

> Note that the key and table parameters of LocalizedString are case-sensitive. You should also use the comment parameter wherever possible to provide context for the translator, to ensure it chooses the most appropriate words or phrases for your application.

To provide translations for the example create language-specific folders es.lproj and fr.lproj, then in each folder create a new text file called Localizable.strings (the folder structure was shown in Figure 12-3). Provide translations for these strings as shown in Table 12-1.

## TABLE 12-1: Localized strings Files

| ES.LPROJ/LOCALIZABLE.STRINGS | FR.LPROJ/LOCALIZABLE.STRINGS |
|---|---|
| "Hello" = "Hola"; | "Hello" = "Bonjour"; |
| "Goodbye" = "Adiós"; | "Goodbye" = "Au revoir"; |
| "OK" = "Sí"; | "OK" = "Oui"; |
| "Cancel" = "Cancelar"; | "Cancel" = "Annuler"; |
| "One" = "Uno"; | "One" = "Un"; |
| "Two" = "Dos"; | "Two" = "Deux"; |
| "Three" = "Tres"; | "Three" = "Trois"; |
