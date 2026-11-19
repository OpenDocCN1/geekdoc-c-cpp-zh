

<key>ProvisionedDevices</key>
<array>
  <string>7ec077dbd5826358...c04f66f19</string>
</array>
<key>TeamIdentifier</key>
<array>
  <string>MCC6DSFPVWZ</string>
</array>
<key>KeyTimeToLive</key>
<integer>90</integer>
<key>UUID</key>
<string>87c4C81E-D87B-4037-95D2-8_9246</string>
<key>Version</key>
<integer>1</integer>
</dict>
</plist>

在之前的配置文件中，请注意 ApplicationIdentifierPrefix，它允许同一开发者编写的不同应用程序共享数据。接下来是创建日期，后跟一个 base64 编码的证书。如果您想知道此字段包含什么，请将其放入文本文件并使用 OpenSSL 进行查看。您需要在内容前加上 -----BEGIN CERTIFICATE----- 并以 -----END CERTIFICATE----- 结束文件。然后您可以使用 openssl 读取证书的内容，如下所示。

```
$ openssl x509 -in /tmp/foo -text
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            4e:f8:0e:0f:d6:75:ac:24
        Signature Algorithm: sha1WithRSAEncryption
        Issuer: C=US, O=Apple Inc., OU=Apple Worldwide Developer
        Relations, CN=Apple Worldwide Developer Relations Certification
        Authority
        Validity
            Not Before: Jun 1 01:44:30 2011 GMT
            Not After : May 31 01:44:30 2012 GMT
        Subject: UID=YCCD/YBZSZ, CN=iPhone Developer: Charles
        Miller (TURR5G4CDL), C=US
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
...
```

接下来是 Entitlements 部分，它列出了由此证书签名的应用程序被允许拥有的权限。在此示例中，由此证书签名的应用程序可以使用指定的钥匙串和应用程序标识符，并拥有 get-task-allow，这是允许进程被调试所必需的。然后，配置文件包括到期日期、配置文件名称以及该配置文件有效的设备 UUID 列表。

在 iOS 设备上，您可以在“设置” > “通用” > “描述文件”（参见图 4.5）中找到已安装的配置文件，也可以在文件系统路径 /var/MobileDevice/ProvisioningProfiles/ 中找到。

![](img/a4b144ae360abaea350d56658929f29a_98_0.png)

图 4.5: 设备上的配置文件列表

## 配置文件的验证方式

配置文件在 libmis 动态库中的 MISProvisioningProfileCheckValidity 函数中进行验证，该库位于 dyld_shared_cache 中。您稍后将再次看到这个重要库。在接受配置文件之前，该函数会验证以下信息：

- 签名证书必须由 Apple iPhone 证书颁发机构颁发。
- 签名证书必须命名为 Apple iPhone OS Provisioning Profile Signing。
- 证书签名链长度不得超过三个环节。
- 根证书必须具有特定的 SHA1 哈希值。
- 配置文件的版本号必须为 1。
- 设备的 UDID 必须存在，或者配置文件必须包含 ProvisionsAllDevices 键。
- 配置文件不得过期。

## 了解应用程序签名

Xcode 可用于签署供开发者使用的应用程序。这些应用程序仅在带有关联配置文件的设备上运行。如果您使用 codesign 工具查看此类应用程序，就会明白原因：

```
$ codesign -dvvv test-dyd.app
Executable=/Users/miller/Library/Developer/Xcode/DerivedData/ip
home-payload/Products/Debug-iphoneos/test-dyd.app/test-dyd
Identifier=Accuvant.test-dyd
Format=bundle with Mach-O thin (armv7)
CodeDirectory v=20100 size=287 flags=0x0(none) hashes=6+5
location=embedded
Hash type=sha1 size=20
CDHash=977d6f8b31cfb225d5a01b401455292a5f89843c
Signature size=4287
Authority=iPhone Developer: Charles Miller (7URR5G4CD1)
Authority=Apple Worldwide Developer Relations Certification Authority
Authority=Apple Root CA
Signed Time=Sep 9, 2011 3:30:50 PM
Info.plist entries=26
Sealed Resources rules=3 files=5
Internal requirements count=1 size=208
```

这段代码显示，该应用程序由单个开发者签署，在此示例中为 Charles Miller。如果手机上没有正确的配置文件，该应用程序将被拒绝。如果将此应用程序提交到 Apple App Store 并获得批准，Apple 将对其签名并提供下载。在此情况下，它可以在任何设备上运行，如下所示：

```
$ codesign -dvvv AngryBirds.app
Executable=/Users/miller/book/iphone-
Book2/AngryBirds.app/AngryBirds
Identifier=com.clickgamer.AngryBirds
Format=bundle with Mach-O thin (armv6)
CodeDirectory v=20100 size=19454 flags=0x0(none) hashes=964+5
location=embedded
Hash type=sha1 size=20
CDHash=8d41cd12ffied5cd6b62ee8ba592f1d41163ac
Signature size=3582
Authority=iPhone OS Application Signing
Authority=Apple iPhone Certification Authority
Authority=Apple Root CA
Signed Time=Jul 25, 2011 6:43:55 AM
Info.plist entries=29
Sealed Resources rules=5 files=694
Internal requirements count=2 size=320
```

现在，该应用程序由 Apple iPhone OS Application Signing 机构签署，所有设备默认都接受此签名。

iPhone 上随附的可执行文件可能像 App Store 应用程序一样签名，但通常使用临时方法签名，如下所示：

```
$ codesign -dvvv ComCenter
Executable=/Users/cmillier/book/iphone-book2/CommCenter
Identifier=com.apple.CommCenter
Format=Mach-O thin (armv7)
CodeDirectory v=20100 size=64249 flags=0x2(adhoc) hashes=313+5
location=embedded
Hash type=sha1 size=20
CDHash=5ce2b6dded23fa9cfdc0dc5b873c79d7dc31ca3ba
Signature=adhoc
Info.plist=not bound
Sealed Resources=none
Internal requirements count=1 size=332
```

单独来看，这个重要的可执行文件将无法运行，因为它未签名。但是，如您稍后将看到，除了拥有特定签名之外，还有其他方式可以使代码受到信任。在此示例中，二进制文件的哈希值直接写入内核中的静态信任缓存。哈希值包含在静态信任缓存中的可执行文件会自动获准运行，就好像它们拥有有效且被接受的签名一样。

## Entitlements 内部

签名的应用程序还可能包含一个 plist 文件，用于指定授予应用程序的一组权限。使用由 Saurik 制作的 `ldid` 工具，您可以列出给定应用程序的权限集合：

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

应用程序标识符为每个应用程序提供唯一前缀。钥匙串访问组为应用程序提供了一种保护其数据的方式。Entitlements 提供了一种机制，允许某些应用程序拥有比其他应用程序更多或更少的特权，即使它们以相同用户身份运行并具有相同的沙盒规则。

此外，如前所述，可授予的权限取决于配置文件，因此 Apple 不仅可以限制某些应用程序的功能，还可以限制特定开发者编写的所有应用程序的功能。

另一个示例是 gdb（GNU 调试器），您可以从 iOS SDK 获取它：

```
# ldid -e /usr/bin/gdb
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
"http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>com.apple.springboard.debugapplications</key>
    <true/>
    <key>get-task-allow</key>
    <true/>
    <key>task_for_pid-allow</key>
    <true/>
</dict>
</plist>
```

您会注意到，gdb 拥有几个额外的权限，这些权限是允许其调试其他应用程序所必需的。您将在即将到来的章节“了解动态代码签名”中了解另一个名为 dynamic-codesigning 的权限。

## 代码签名强制执行的工作原理

实际的代码签名强制执行发生在内核的虚拟内存系统中。单个内存页以及整个进程都会被检查，以查看它们是否源自签名代码。

## 收集和验证签名信息

加载可执行代码时，内核会检查它是否包含代码签名，该签名通过 LC_CODE_SIGNATURE 加载命令存储：

```
$ otool -l /CommonsCenter | grep -A 5 SIGN
    cmd LC_CODE_SIGNATURE
cmdsize 16
dataoff 1280832
datasize 7424
```

查找并解析此内容的内核代码位于 XNU 的 bsd/kern/mach_loader.c 文件的 parse_machfile 函数中：

```
parse_machfile(
    struct vnode    *vp,
```

