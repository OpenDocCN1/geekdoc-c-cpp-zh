The extra Trident token is designed to help developers determine when Internet Explorer 8 is running in compatibility mode. In that case the MSIE version becomes 7, but the Trident version remains in the user-agent string:

```
`Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 5.1; Trident/4.0)`
```

Adding this extra token makes it possible to determine if a browser is Internet Explorer 7 (in which case there is no Trident token) or Internet Explorer 8 running in compatibility mode.

Internet Explorer 9 slightly changed this format. The Mozilla version was incremented to 5.0, and the Trident version was also incremented to 5.0. The default user-agent string for Internet Explorer 9 looks like this:

```
`Mozilla/5.0 (compatible; MSIE 9.0; Windows NT 6.1; Trident/5.0)`
```

When Internet Explorer 9 runs in compatibility mode, the old Mozilla version and MSIE version are restored while the Trident version remains at 5.0. For example, the following user-agent string is Internet Explorer 9 running in Internet Explorer 7 compatibility mode:

```
`Mozilla/4.0 (compatible; MSIE 7.0; Windows NT 6.1; Trident/5.0)`
```

All of these changes were made to ensure that past user-agent detection scripts continue to work correctly while enabling new scripts to have additional information.

# ## Gecko

The Gecko rendering engine is at the heart of Firefox. When Gecko was first developed, it was as part of the generic Mozilla browser that was to become Netscape 6. A specification was written for Netscape 6, indicating how the user-agent string should be constructed in all future versions. The new format represented a fairly drastic departure from its relatively simple user-agent string used through version 4.x. The format is as follows:

```
`Mozilla/MozillaVersion (Platform; Encryption; OS-or-CPU; Language; PreleaseVersion)Gecko/GeckoVersion ApplicationProduct/ApplicationProductVersion`
```

A lot of thought went into this remarkably complex user-agent string. The following table lists the meaning of each section.

| STRING | REQUIRED? | DESCRIPTION |
| :--- | :--- | :--- |
| MozillaVersion | Yes | The version of Mozilla. |
| Platform | Yes | The platform on which the browser is running. Possible values include Windows, Mac, and X11 (for Unix X-windows systems). |
| Encryption | Yes | Encryption capabilities: U for 128-bit, I for 40-bit, or N for no encryption. |