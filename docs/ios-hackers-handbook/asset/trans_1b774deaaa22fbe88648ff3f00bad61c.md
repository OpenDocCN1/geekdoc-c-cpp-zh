

## 清单 3.1: unlock.m

```
#import <stdio.h>
#import <stdlib.h>
#import <unistd.h>

#import <Foundation/Foundation.h>

extern int MKBUnlockDevice(NSData* passcode, int flags);
extern int MKBGetDeviceLockedState();
extern int MKBDeviceUnlockedSinceBoot();

void usage(char* argv0)
{
    fprintf(stderr, "usage: %s [ -B | -p <passcode> ]\n", argv0);
    exit(EXIT_FAILURE);
}

int try_unlock(const char* passcode)
{
    int ret;

    NSString* nssPasscode = [[NSString alloc] initWithCString:passcode];
    NSData* nsdPasscode = [nssPasscode dataUsingEncoding:NSUTF8StringEncoding];

    ret = MKBUnlockDevice(nsdPasscode, 0);
    return ret;
}

void try_passcode(const char* passcode)
{
    int ret;

    NSString* nssPasscode = [[NSString alloc] initWithCString:passcode];
    NSData* nsdPasscode = [nssPasscode dataUsingEncoding:NSUTF8StringEncoding];

    ret = MKBUnlockDevice(nsdPasscode, 0);
    printf("MKBUnlockDevice returned %d\n", ret);

    ret = MKBGetDeviceLockedState();
    printf("MKBGetDeviceLockedState returned %d\n", ret);
}

void get_state()
{
    int ret;

    ret = MKBDeviceUnlockedSinceBoot();
    printf("MKBDeviceUnlockedSinceBoot returned %d\n", ret);

    ret = MKBGetDeviceLockedState();
    printf("MKBGetDeviceLockedState returned %d\n", ret);
}

int main(int argc, char *argv[])
{
    char c;
    int i, mode = 0;
    char* passcode = NULL;
    int ret;

    while ((c = getopt(argc, argv, "p:B")) != EOF) {
        switch (c) {
        case 'p': // Try given passcode
            mode = 1;
            passcode = strdup(optarg);
            break;

        case 'B': // brute force mode
            mode = 2;
            break;

        default:
            usage(argv[0]);
        }
    }

    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];

    switch (mode) {
    case 0: // Just show state
        get_state();
        break;

    case 1: // Try a given passcode
        get_state();
        try_passcode(passcode);
        set_state();
        break;

    case 2: // Brute force numeric passcode
        get_state();

        for (i = 0; i < 10000; i++) {
            char pc[5];
            sprintf(pc, "%04d", i);

            if (try_unlock(pc) == 0) {
                printf("Success! PINCODE %s\n", pc);
                break;
            }
        }

        get_state();

        break;
    }

    [pool release];

    return 0;
}
```

错误猜测会指数性地增加延迟。此外，设备可能被配置为在多次错误密码尝试后擦除其所有数据。然而，这些防御措施仅由 iOS 用户界面强制执行。如果攻击者能够越狱 iOS 设备并在其上运行自定义软件，他们可以编写自定义工具，通过较低级别的接口验证密码猜测。例如，私有 MobileKeyBag 框架包含用于用给定密码字符串解锁设备（`MKBUnlockDevice`）并确定设备当前是否处于锁定状态（`MKBGetDeviceLockedState`）的函数。这些函数是内核中 IOKit 驱动程序的简单前端，允许你编写一个在越狱手机上运行的简单密码猜测工具。此类工具的示例显示在清单 3.1 中。为了正常工作，此程序必须编译并获得一个权利 blob（如果从此书的源代码包构建，这将自动完成）。如果使用 `-b` 选项运行编译后的工具，它将遍历所有可能的四位简单密码并尝试用每个密码解锁设备。如果成功，它将终止并打印出猜测到的密码。

通过计时每次猜测所需的时间，你可以计算设备上的破解速率，并用它来评估各种密码复杂度的强度。在 iPhone 4 上，密码猜测速率大约为每秒 918 次猜测。这意味着，最坏情况下，四位密码将在 18 分钟内被猜出。iPhone 4 上各种长度和复杂度要求的密码的最坏情况猜测时间如表 3.3 所示。“字母数字”复杂度级别假设密码由 10 个数字和大小写字母组成。“复杂”复杂度级别添加了 iOS 键盘上可用的 35 个符号字符。由于必须在创建密码的设备上攻击该密码，你可以看到，六位字母数字密码对暴力攻击相当强。请记住，智能字典攻击可能高效得多。

| 密码长度 | 复杂度 | 时间 |
|---|---|---|
| 4 | 数字 | 18 分钟 |
| 4 | 字母数字 | 19 天 |
| 6 | 字母数字 | 196 年 |
| 8 | 字母数字 | 755 千年 |
| 8 | 字母数字, 复杂 | 2700 万年 |

## iPhone 数据保护工具

由 Jean-Baptiste Bédrune 和 Jean Sigwald 编写的 iPhone 数据保护工具是一个开源 iOS 取证工具包。这些工具基于他们对 iOS 4 和 5 中数据保护实现的逆向工程，以及通过利用已知 DFU 模式 bootrom 漏洞在设备上启动自定义 ramdisk 镜像的能力。（有关越狱的更多详细信息，请参见第 10 章。）

iPhone 数据保护工具使用自定义 ramdisk 启动目标设备，该 ramdisk 通过 USB 连接启用 SSH 访问。自定义 ramdisk 还包括用于枚举设备信息、对四位密码执行暴力攻击以及解密系统密钥包（如果设置了密码，这需要知道或猜测密码）的工具。它还可用于复制设备数据分区的原始镜像。

### 安装先决条件

iPhone 数据保护工具最好在 Mac OS X Lion (10.7) 上使用 Xcode 4.2 或更高版本和 iOS 5 SDK 构建。假设你已经安装了这些，你还需要安装一些额外的命令行工具、系统软件和 Python 模块来构建和使用 iPhone 数据保护工具。

一些小型命令行工具将安装到 `/usr/local/bin`。如果该目录不存在，你需要创建它：

```
$ sudo mkdir -p /usr/local/bin
```

接下来，你需要下载并安装 `lldid`，这是一个用于查看和操作代码签名及嵌入式权利 plists 的小工具：

```
$ curl -O http://networkpx.googlecode.com/files/lldid
  % Total    % Received % Xferd   Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100 32016  100 32016    0     0  91485      0 --:--:-- --:--:-- --:--:-- 123k
$ chmod a+x lldid
$ sudo mv lldid /usr/local/bin/
```

如果你在安装 Xcode 时未选择 UNIX 开发支持，则需要手动为 codesign_allocate 创建符号链接：

```
$ sudo ln -s /Developer/Platforms/iPhoneOS.platform/Developer/usr/bin/codesign_allocate /usr/local/bin
```

要修改现有 ramdisk，iPhone 数据保护工具包含一个 FUSE 文件系统，它理解 iOS 用于固件文件的 IMG3 文件格式。如果你的系统未安装 MacFUSE 或 OSXFuse，你应该安装最新版本的 OSXFuse，目前它比 MacFUSE 支持更好。你可以从 http://osxfuse.github.com 下载并安装它，或使用此处所示的命令行示例：

```
$ curl -o -L https://github.com/downloads/osxfuse/osxfuse/OSXFUSE-2.3.8.dmg
% Total % Received % Xferd Average Speed Time Time Time Current
100 4719k 100 4719k 0 0 1375k 0 0:00:03 0:00:03 --:--:-- 1521k
$ hdiutil mount OSXFUSE-2.3.8.dmg
Checksumming Gesante Disk (Apple_HFS : 0)...
........................................................................
Gesante Disk (Apple_HFS : 0): verified CRC32 $D9B1950D
/dev/disk1
$ sudo installer -pkg /Volumes/FUSE\ for\ OS\ X/Install\ OSXFUSE\ 2.3.pkg \
-target /
installer: Package name is FUSE for OS X (OSXFUSE)
installer: Installing at base path /
installer: The install was successful.
$ hdiutil eject /Volumes/FUSE\ for\ OS\ X/
disk1 unmounted
disk1 ejected.
```

iPhone 数据保护工具的 Python 脚本需要 Python Cryptography Toolkit (PyCrypto) 来解密固件镜像以及受数据保护保护的文件或钥匙串项目。你可以使用 Python 的 easy_install 命令快速安装此库。你应该确保它同时为 32 位 x86 和 64 位 x86_64 构建，如下所示：

```
$ sudo ARCHFLAGS="-arch i386 -arch x86_64" easy_install pycrypto
Searching for pycrypto
Reading http://pypi.python.org/simple/pycrypto/
Reading http://pycrypto.sourceforge.net
Reading http://www.amk.ca/python/code/crypto
Reading http://www.pycrypto.org/
Best match: pycrypto 2.5
Downloading http://ftp.dlitz.net/pub/dlitz/crypto/pycrypto/pycrypto-2.5.tar.gz
Processing pycrypto-2.5.tar.gz
```

