
```
('allow', 'path = "/private/var/db/mds/messages/se_SecurityMessages*"'),
('allow', 'path = "/private/var/root*"'),
('allow', 'path = "/Library/Preferences*"'),
('if',
('file-mode = 4',
[('allow', 'path = "/usr/sbin"'),
('allow', 'path = "/usr/lib*"'),
('allow', 'path = "/System*"'),
('allow', 'path = "/usr/share*"'),]),
('allow', 'path = "/private/var/db/timezone/localtime*"'),
('allow', 'path = "/dev/urandom*"'),
('allow', 'path = "/dev/random"'),
('allow', 'path = "/dev/null*"'),
('allow', 'path = "/dev/zero*"'),
('allow', 'path = "/dev/aes_0*"'),
('allow', 'path = "/dev/dtracehelper*"'),
('allow', 'path = "/dev/sha1_0*"'),
('allow', 'path = "/private/etc/master.passwd"'),
('allow', 'path = "/private/var/log/racoon.log*"'),
('allow', 'path = "/Library/Keychains/System.keychain*"'),
('allow', 'path = "/private/var/db/mds/system/mdsDirectory.db*"'),
('allow', 'path = "/private/var/db/mds/system/mds.lock*"'),
('allow', 'path = "/private/var/db/mds/system/mdsObject.db*"'),
('allow', 'path = "/var/log/racoon.log*"'),
'deny (with report)']),
[('file-read-metadata',],
[('allow', 'path = "/tmp*"'),
('allow', 'path = "/var*"'),
('allow', 'path = "/etc*"'),
('allow', 'path = "/private/var/run/racoon*"'),
('allow', 'path = "/private/var/preferences/SystemConfiguration/com.apple.ipsec.plist*"'),
('allow', 'path = "/private/etc/racoon*"'),
('allow', 'path = "/Library/Managed Preferences*"'),
('allow', 'path = "/private/var/db/mds/messages/se_SecurityMessages*"'),
('allow', 'path = "/private/var/root*"'),
('allow', 'path = "/Library/Preferences*"'),
('if',
('file-mode = 4',
[('allow', 'path = "/usr/sbin"'),
('allow', 'path = "/usr/lib*"'),
('allow', 'path = "/System*"'),
('allow', 'path = "/usr/share*"'),]),
('allow', 'path = "/private/var/db/timezone/localtime*"'),
('allow', 'path = "/dev/urandom*"'),
('allow', 'path = "/dev/random"'),
('allow', 'path = "/dev/null*"'),
('allow', 'path = "/dev/zero*"'),
('allow', 'path = "/dev/aes_0*"'),
('allow', 'path = "/dev/dtracehelper*"'),
```
```
('allow', 'path = "/dev/sha1_0*"'),
('allow', 'path = "/private/etc/master.passwd"'),
('allow', 'path = "/private/var/log/racoon.log"'),
('allow', 'path = "/Library/Keychains/System.keychain"'),
('allow', 'path = "/private/var/db/mds/system/mdsDirectory.db"'),
('allow', 'path = "/private/var/db/mds/system/mds.lock"'),
('allow', 'path = "/private/var/db/mds/system/mdsObject.db"'),
('allow', 'path = "/var/log/racoon.log"'),
'deny (with report)']
```
```
(file-write-data
'file-write-create',
'file-write-flag',
'file-write-mode',
'file-write-mount',
'file-write-owner',
'file-write-setuid',
'file-write-times',
'file-write-unlink',
'file-write-unmount',
'file-write-xattr']
```
```
(allow, 'path = "/private/var/run/racoon.pid"'),
('allow', 'path = "/private/var/run/racoon.sock"'),
('allow', 'path = "/private/var/log/racoon.log"'),
('allow', 'path = "/Library/Keychains/System.keychain"'),
('allow', 'path = "/private/var/db/mds/system/mdsDirectory.db"'),
('allow', 'path = "/private/var/db/mds/system/mds.lock"'),
('allow', 'path = "/private/var/db/mds/system/mdsObject.db"'),
('allow', 'path = "/var/log/racoon.log"'),
'deny (with report)']
```
```
(file-write-data
(allow, 'path = "/dev/zero"'),
('allow', 'path = "/dev/aes_0*"'),
('allow', 'path = "/dev/dtracehelper"'),
('allow', 'path = "/dev/sha1_0*"'),
('allow', 'path = "/dev/null"'),
('allow', 'path = "/private/var/run/racoon.pid"'),
('allow', 'path = "/private/var/run/racoon.sock"'),
('allow', 'path = "/private/var/log/racoon.log"'),
('allow', 'path = "/Library/Keychains/System.keychain"'),
('allow', 'path = "/private/var/db/mds/system/mdsDirectory.db"'),
('allow', 'path = "/private/var/db/mds/system/mds.lock"'),
('allow', 'path = "/private/var/db/mds/system/mdsObject.db"'),
('allow', 'path = "/var/log/racoon.log"'),
'deny (with report)']
```
```
(allow, 'path = "/private/var/run/racoon.pid"'),
('allow', 'path = "/private/var/run/racoon.sock"'),
('allow', 'path = "/private/var/log/racoon.log"'),
('allow', 'path = "/Library/Keychains/System.keychain"'),
('allow', 'path = "/private/var/db/mds/system/mdsDirectory.db"'),
('allow', 'path = "/private/var/db/mds/system/mds.lock"'),
('allow', 'path = "/private/var/db/mds/system/mdsObject.db"'),
('allow', 'path = "/var/log/racoon.log"'),
'deny (with report)']
```
```
(iokit-open
('allow', 'iokit-user-client-class == "RootDomainUserClient"'),
'deny (with report)']
```
```
(allow, 'ipc-posix-sem', 'ipc-posix-shm'),
[('allow', 'ipc-private-name == "com.apple.securityd"', 'deny (with report)']
[('ipc-posix-shm')]
```
```
([("allow", 'ipc-posix-name == "com.apple.AppleDatabaseChanged"' ),
 ("allow", 'ipc-posix-name == "apple.shm.notification_center"' ),
 ("allow", 'ipc-posix-name == "com.apple.securityd"' ),
 ("deny (with report)")]
 ("sysctl*"),
 ("sysctl-read",
 "sysctl-write",
 "mach-lookup",
 "mach-register",
 "sysv-socket",
 "priv",
 "priv-adjtime",
 "priv-netinet*",
 "priv-netinet-reservedport"),
 ("allow")]
```
```
([("mach-global-name", "mach-lookup")],
 ("allow", 'mach-global-name == "com.apple.ocspd"' ),
 ("allow", 'mach-global-name == "com.apple.securityd"' ),
 ("allow", 'mach-global-name == "com.apple.system.notification_center"' ),
 ("allow", 'mach-global-name == "com.apple.system.logger"' ),
 ("allow", 'mach-global-name == "com.apple.system.DirectoryService.membership_v1"' ),
 ("allow"),
 ("allow", 'mach-global-name == "com.apple.system.DirectoryService.libinfo_v1"' ),
 ("allow", 'mach-global-name == "com.apple.bsd.dirhelper"' ),
 ("allow", 'mach-global-name == "com.apple.SecurityServer"' ),
 ("deny (with report)")]
```
```
([("network*", "network-inbound", "network-bind")],
 ("allow", 'local.match(udp:"500")'),
 ("allow", "remote.match(udp:*")),
 ("allow", 'path = "/private/var/run/racoon.sock"'),
 ("allow", 'local.match(udp:"4500")'),
 ("deny (with report)")]
```
```
([("network-outbound")],
 ("deny (with report)"),
 ("path.match(\"*/private/tmp/launchd-{0-9}\\..*(\"|\")/sock$\")"),
 ("deny (with report)"),
 ("path = \"/private/var/com/launchd/sock\""),
 ("allow", 'path = "/private/var/run/asl_input"'),
 ("allow", 'path = "/private/var/run/syslog"'),
 ("allow", 'path = "/private/var/tmp/launchd"'),
 ("allow", 'local.match("500")'),
 ("allow", 'remote.match(udp:*')),
 ("allow", 'path = "/private/var/run/racoon.sock"'),
 ("allow", 'local.match(udp:"4500")'),
 ("deny (with report)")]
```
```
([("signal")],
 ("allow")],
 target = self", 'deny (with report)')]
```

The only thing not covered here are the details of the regular expression format. The AppleMatch kernel extension performs this matching and dictates the binary format, while the user space libMatch does the compilation from regular expression to regex blob embedded in the sandbox profile. The compiled regular expression format is slightly different from the one described in www.semanticscope.com/research/BHDC2011/BHDC2011-Paper.pdf but the differences are mostly cosmetic. As with the bytecode format of the profiles, the best documentation for this is in the included software package. There is a script, redis.py, that converts compiled regex blobs into the equivalent regular expression.

## How Sandboxing Impacts App Store versus Platform Applications

Having looked at the implementation of the sandbox in extreme detail, you should ask how this feature is currently used. The details of the profiles used are not well documented, but it is well known that the sandbox restricts those applications downloaded from the App Store. Additionally, many of the platform applications like MobileSafari and MobileMail are also placed into a sandbox. How are these applications launched under the sandbox? How is each App Store application restricted to its own container directory? These are the questions answered in this section.

Surprisingly, neither App Store applications nor platform applications call sandbox_init or friends directly. Also, though there is an option to launch an application through launchd with a sandbox profile, we found no built-in applications using this functionality. Fortunately, some strings in the kernel extension point the way to the answer:

```
___cstring:805FDA21 aPrivateVarMobl DCB "/private/var/mobile/Applications/*",0
...
___cstring:805BD6F6 aSandboxIgnorin DCB "Sandbox: ignoring builtin profile for
platform app: %s",0x0,0
```

Following cross-references to these strings show that they both are used in the function sbx_cred_label_update_execve. This function is called whenever a new executable image is loaded. Remember, the TrustedBSD functions are called regardless of whether the current process has initialized the sandbox. If the sandbox has not yet been initialized, most functions return early with no check. In this case, sbx_cred_label_update_execve first calculates the path for the loaded executable image. If the executable is under /private/var/mobile/Applications, the built-in sandbox profile, "container", will be loaded and the path under the above directory will be added as an extension. This extension is what enables the same container profile to be used for all the App Store applications despite the fact that they reside in different subdirectories. It mirrors the example given in the first section of this chapter.

Platform applications, such as MobileSafari, are not placed under the App Store directory structure. For these applications, a sandbox profile can be specified in the embedded entitlements portion of the code signing load command of a Mach-O executable. Following is a transcript dumping the embedded entitlements of MobileSafari:
