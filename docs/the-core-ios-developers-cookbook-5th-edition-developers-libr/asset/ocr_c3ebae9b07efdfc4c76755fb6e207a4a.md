Handlers extend launching to allow applications to do something with the URL that's been passed to it. They might open a specific data file, retrieve a particular name, display a certain image, or otherwise process information included in the call.

# Declaring the Scheme

To declare your URL scheme, edit the URL Types section of the Target > Info editor (see Figure 11-10) and list the URL schemes you will use. The Info.plist section created by this declaration looks like this:

```
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleURLName</key>
        <string>com.sadun.urlSchemeDemonstration</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <string>x-yzx</string>
        </array>
    </dict>
</array>
```

![](bbox=[0.135, 0.502, 0.825, 0.602])

Figure 11-10 Add custom URL schemes in the URL Types section of the Target > Info editor.

The CFBundleURLTypes entry consists of an array of dictionaries that describe the URL types the application can open and handle. Each dictionary is quite simple. Each one contains two keys: a CFBundleURLName (which defines an arbitrary identifier) and an array of CFBundleURLSchemes.

The schemes array provides a list of prefixes that belong to the abstract name. You can add one scheme or many. This following example declares just one. You might want to prefix your name with an x (for example, x-sadun-services). Although the iOS family is not part of any standards organization, an x prefix indicates that this is an unregistered name. A draft specification for x-callback-url is under development at http://x-callback-url.com.

A number of informal registries have popped up so iOS developers can share their schemes in central listings. You can discover services you want to use and promote services you offer. Each registry lists services and their URL schemes and describes how other developers can use these services. Some of these registries include http://handleopenurl.com, http://wiki.akosma.com/iPhone_URL_Schemes, and http://appolicious.com/iPhone.