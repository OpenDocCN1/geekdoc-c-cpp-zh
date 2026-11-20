Here it's not so clear if these are directives. The real problem here is that this code will be compiled into the shipping game and it's more likely someone might accidentally leave a check box turned on before checking in. Of course, the real issue is the fact that there is extra code being checked into the shipping version of the game that doesn't need to be there.

```
public bool unityEditor = false;
```

Of course, we could actually leave these check boxes on or off based on how they are being used. However, the automation provided by simply adding `#if UNITY_EDITOR` is preferable, and also less prone to mistakes. Before moving on, it should be mentioned that along with `#define` there's also `#undef`.

```
#undef UNITY_EDITOR
/* hides the UNITY_EDITOR define from this file */
```

This immediately undefines the UNITY_EDITOR directive and anything relying on this will deactivate.

# 7.11.3 Mobile Development

In a previous exercise we wrote a file to the project directory. In the code a `StreamWriter` was used to create and write text to a file.

```
// something like this doesn't work for Android?!
string filePath = System.IO.Directory.GetCurrentDirectory();
filePath += "\\fileData.txt";
string contents = "Editor File Data.";
```

We use the `System.IO.Directory.GetCurrentDirectory()` function to find where the Assets directory is located that Unity is currently using. With this the Unity 3D Editor is able to locate and write to the file, in this case we're writing "Editor File Data." However, if we used this in a mobile device we'd run into a few problems.

Unfortunately, iOS requires several hurdles to jump to become a developer and some of them are financial. Android doesn't offer as many blockades to development, so if you are an Android phone user, you'll be able to try this out yourself.

If you don't have access to an Android device don't worry, we'll cover the most important parts, which include how directives work in a mobile platform.

If you're not an Android developer, follow the link below to switch your phone over to enable developer options. Every phone is a bit different, so it's best to get the how to from the creators of Android—Google. https://developer.android.com/studio/debug/dev-options#enable

Android is included in the different target platforms that Unity can produce a build. In short you'll need to do the following:

+   1. Open Settings
+   2. Scroll down to System. (Android 8 or newer)
+   3. Scroll down to Build number and tap on it 7 times.
+   4. Go back one screen and you'll see the Developer Options
+   5. Select that and enable USB Debugging.

Now you're officially an Android Developer. Plug your phone into your computer's USB port and allow your computer to talk to your phone.