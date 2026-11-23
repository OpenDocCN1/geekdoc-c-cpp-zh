Spain. By contrast, some iPhone users will use fr-CA (French spoken in Canada) or es-US (Spanish spoken in the United States). Common region codes for English include en-US, en-GB, en-CA, en-AU, and en-NZ (for the United States, Great Britain, Canada, Australia, and New Zealand, respectively).

In addition to locales defined by a language and region code are some custom locale tags such as zh-Hana (simplified Chinese script) and zh-Hant (traditional Chinese script) that aren’t linked to a specific region.

> The locale identifiers in the preceding text used the .NET formatting with a dash (-) separating the language and region. iPhone OS methods use an underscore (_) instead.
> 
> Both formats are used in this chapter because some examples use MonoTouch methods calling into the iPhone framework and others use the .NET class libraries (in the System.Globalization namespace).
> 
> Both follow the convention of lowercase for the language code and uppercase for the region code.

# DISPLAYING MULTIPLE LANGUAGES

Developers building applications without considering other languages frequently “hardcode” text into the application — in the case of the iPhone the text could be in constants or variables, directly assigned to UIKit objects

```
var greeting = "Hello world";
MyLabel.Text = "First name";
```

or even embedded in the XIB files that define your views. Images, audio, and video resources may be similarly “hardcoded.” Such an application has not been internationalized and therefore cannot be localized (unless the developer was to go into the code and replace every language-specific piece with the equivalent in another language).

The process of internationalization requires the separation of text, images, and so on from the code so that you can create different versions of that content for each locale. Once you have separated the content you just need to load the correct values based on the user’s language and locale settings.

The iPhone OS facilitates internationalization with these features:

+   Language-specific (.lproj) folders: You can place certain content, such as images and .strings files (more on the latter) in these folders and the operating system will know where to look for them when the following two methods are called. The folders are named with the two-character language code for their contents, such as en.lproj, fr.lproj, and es.lproj.

+   .strings files: Specially formatted text files that contain translations for individual pieces of strings. The default file in each language-specific folder is called Localizable.strings.