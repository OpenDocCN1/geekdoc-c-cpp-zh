```
#define SBSApplicationLaunchUnlockDevice 4
#define SBSApplicationLaunchDebugOnNextLaunch_plus_SBSApplicationLaunch
WaitForDebugger 0x402

bool SBSOpenSensitiveURLAndUnlock(CFURLRef url, char flags);

int main(int argc, char **argv) {
    if(argc != 2) {
        fprintf(stderr, "* Usage: sbopener url\n");
    }

    CFURLRef cu = CFURLCreateWithBytes(NULL, argv[1],
    strlen(argv[1]), kCFStringEncodingUTF8, NULL);
    if(!cu) {
        fprintf(stderr, "* invalid URL\n");
        return 1;
    }

    int fd = dup(2);
    close(2);
    bool ret = SBSOpenSensitiveURLAndUnlock(cu, 1);
    if(!ret) {
        dup2(fd, 2);
        fprintf(stderr, "* SBSOpenSensitiveURLAndUnlock failed\n");
        return 1;
    }

    return 0;
}
```

This program simply calls the SBSOpenSensitiveURLAndUnlock API from the private SpringBoardServices framework on the URL passed in as a command-line argument. You can build it with the following commands:

```
/Developer/Platforms/iPhoneOS.platform/Developer/usr/bin/gcc -x objective-c -arch armv6 -isysroot /Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS5.0.sdk -F /Developer/Platforms/iPhoneOS.platform/Developer/SDKs/iPhoneOS5.0.sdk/System/Library/PrivateFrameworks -g -framework Foundation -framework SpringBoardServices -o sbopener sbopener.c
```

Then you need to give it the proper entitlement to work:

```
codesign -fs 'iPhone Developer' --entitlements ent.plist sbopener
```

Here you'll need to have previously downloaded a developer certificate from Apple. The file ent.plist contains the necessary entitlements and looks like this:

```
<dict>
    <key>com.apple.springboard.debugapplications</key>
    <true/>
    <key>com.apple.springboard.opensensitiveurl</key>
    <true/>
</dict>
```