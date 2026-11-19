The executables that ship on an iPhone may be signed like the App Store apps, but typically, they are signed with an ad hoc method as shown here:

```
$ codesign -dvvv ComCenter
Executable=/Users/cmillier/book/iphone-book2/CommCenter
Identifier=com.apple.CommCenter
Format=Mach-O thin (armv7)
CodeDirectory v=20100 size=64249 flags=0x2(adhoc) hashes=313+5
location=embedded
Hash type=sha1 size=20
CDHash=5ce2b6dded23fa9cfdc0dc5b873c79d7dc31ca3ba
$ignature=adhoc
Info.plist=not bound
Sealed Resources=none
Internal requirements count=1 size=332
```

Alone, this important executable would not execute, because it is not signed. However, as you see shortly, there are other ways besides having a particular signature, that code is still trusted. In this case, the binary's hash is baked right into the kernel in the static trust cache. Executables whose hashes are contained in the static trust cache are automatically allowed to execute as if they had a valid and accepted signature.

# ## Inside Entitlements

Signed applications may also contain a plist file specifying a set of entitlements to grant the application. Using the `ldid` tool, produced by Saurik, you can list the set of entitlements for a given application:

```
# ldid -e AngryBirds
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
<key>application-identifier</key>
<string>G8PVR3624J.com.clickgamer.AngryBirds</string>
<key>aps-environment</key>
<string>production</string>
<key>keychain-access-groups</key>
<array>
<string>G8PVR3624J.com.clickgamer.AngryBirds</string>
</array>
</dict>
</plist>
```

The application identifier provides a unique prefix for each application. The keychain-access group provides a way for apps to secure their data. Entitlements provide a mechanism for some apps to have more or fewer privileges than other apps, even if they are running as the same user and have the same sandbox