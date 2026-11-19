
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

此处未涵盖的唯一内容是正则表达式格式的详细信息。AppleMatch 内核扩展执行此匹配并规定二进制格式，而用户空间 libMatch 负责将正则表达式编译为嵌入沙盒配置文件的 regex blob。编译后的正则表达式格式与 www.semanticscope.com/research/BHDC2011/BHDC2011-Paper.pdf 中描述的略有不同，但差异大多只是表面上的。与配置文件的字节码格式一样，关于此的最佳文档包含在随附的软件包中。有一个名为 redis.py 的脚本，可将编译后的 regex blob 转换为等效的正则表达式。

## 沙盒对 App Store 应用与平台应用的影响

在极其详细地了解沙盒实现后，你应该思考当前如何使用此功能。所使用配置文件的详细信息文档并不完善，但众所周知，沙盒限制了从 App Store 下载的应用程序。此外，许多平台应用程序（如 MobileSafari 和 MobileMail）也被置于沙盒中。这些应用程序如何在沙盒下启动？每个 App Store 应用程序如何被限制在其自己的容器目录中？本节将回答这些问题。

令人惊讶的是，App Store 应用程序和平台应用程序都不会直接调用 sandbox_init 或相关函数。此外，尽管可以通过带有沙盒配置文件的 launchd 启动应用程序，但我们未发现任何内置应用程序使用此功能。幸运的是，内核扩展中的一些字符串指明了答案：

```
___cstring:805FDA21 aPrivateVarMobl DCB "/private/var/mobile/Applications/*",0
...
___cstring:805BD6F6 aSandboxIgnorin DCB "Sandbox: ignoring builtin profile for
platform app: %s",0x0,0
```

对这些字符串的交叉引用显示，它们都用于函数 sbx_cred_label_update_execve。每当加载新的可执行镜像时，都会调用此函数。请记住，无论当前进程是否已初始化沙盒，TrustedBSD 函数都会被调用。如果沙盒尚未初始化，大多数函数会在不执行检查的情况下提前返回。在这种情况下，sbx_cred_label_update_execve 首先计算加载的可执行镜像的路径。如果可执行文件位于 /private/var/mobile/Applications 下，则会加载内置沙盒配置文件 "container"，并将上述目录下的路径作为扩展添加。正是此扩展使得相同的容器配置文件可用于所有 App Store 应用程序，尽管它们位于不同的子目录中。这与本章第一部分给出的示例相呼应。

平台应用程序（如 MobileSafari）不位于 App Store 目录结构下。对于这些应用程序，可以在 Mach-O 可执行文件的代码签名加载命令的嵌入式 entitlements 部分中指定沙盒配置文件。以下是转储 MobileSafari 嵌入式 entitlements 的记录：
