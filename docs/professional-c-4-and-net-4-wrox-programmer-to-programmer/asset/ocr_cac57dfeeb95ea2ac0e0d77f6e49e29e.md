# Using Custom Resource Messages

For the welcome message, you have to translate the hard-coded strings. The following table shows the translations for German and French. You can write custom resource messages directly in the file Resources.resx and the language-specific derivations. Of course, you can also create a new resource file.

| NAME | ENGLISH | GERMAN | FRENCH |
| :--- | :--- | :--- | :--- |
| GoodMorning | Good Morning | Guten Morgen | Bonjour |
| GoodAfternoon | Good Afternoon | Guten Tag | Bonjour |
| GoodEvening | Good Evening | Guten Abend | Bonsoir |
| Message1 | This is a localization sample. | Das ist ein Beispiel mit Lokalisierung. | C'est un exemple avec la localisation. |

The source code of the method WelcomeMessage() must also be changed to use the resources. With strongly-typed resources, there is no need to instantiate the ResourceManager class. Instead, the properties of the strongly typed resource can be used:

```
public static void WelcomeMessage()
{
    DateTime now = DateTime.Now;
    string message;
    if (now.Hour <= 12)
    {
        message = Properties.Resources.GoodMorning;
    }
    else if (now.Hour <= 19)
    {
        message = Properties.Resources.GoodAfternoon;
    }
    else
    {
        message = Properties.Resources.GoodEvening;
    }
    MessageBox.Show(String.Format("{0}\n{1}", message,
        Properties.Resources.Message);
}
```

When the program is started using English, German, or French, you will get the message box with the appropriate language.

# Automatic Fallback for Resources

For the French and German versions in the example, all the resources are located inside the satellite assemblies. If you are not using these versions, then all the values of labels or text boxes are changed; this is not a problem at all. You must have only the values that will change in the satellite assembly; the other values will be taken from the parent assembly. For example, for de-AT (Austria), you could change the value for the Good Afternoon resource to Grüß Gott while leaving the other values intact. During runtime, when looking for the value of the resource Good Morning, which is not located in the de-AT satellite assembly, the parent assembly would be searched. The parent for de-AT is de. In cases where the de assembly does not have this resource either, the value would be searched for in the parent assembly of de, the neutral assembly. The neutral assembly does not have a culture code.

> Keep in mind that with the culture code of the main assembly you shouldn't define any culture!