# Accessing the User's Locale

```
6 NSLocale *l =
7 [NSLocale autoupdatingCurrentLocale];
8 NSString *language =
9 [(id objectForKey: NSLocaleIdentifier];
10 NSString *humanReadableLanguage =
11 [(id displayNameForKey: NSLocaleIdentifier
12 values: language]);
```

From: locale.m

If your program interacts with the user directly
in any way, you will probably want to localize it
at some point. Objective-C provides a lot of rich
facilities for doing this.

The NSLocale object encapsulates a locale.
There are several ways of getting instances
of this class. If you send a +systemLocale
message, you will get the system locale.
However, this is not something you should
normally use. It is the fallback locale for when
the user’s locale does not work correctly.

You can get the user’s current locale in two
ways. Sending a +currentLocale message
returns a locale object that encapsulates the
current locale. If the user selects a new locale,
a NSCurrentLocaleDidChangeNotification
will be posted, and you can get a new locale object
for the new locale.

Alternatively, you can send an
+autoupdatingCurrentLocale message to the
class. This returns a locale object that will