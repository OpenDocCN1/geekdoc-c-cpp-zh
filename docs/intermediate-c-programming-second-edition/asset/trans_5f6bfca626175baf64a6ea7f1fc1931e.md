

## 第12章 版本控制

### 12.1 版本控制概述

编写软件是一个过程：功能逐步添加，软件会经历多个版本。每个新版本包含新功能或错误修复。版本控制系统管理这些版本，并支持许多与版本相关的活动，例如

- 创建快照。在功能完成或错误修复后，软件开发人员通过创建新版本来拍摄快照。
- 比较不同版本。版本控制工具可以逐行比较不同版本。当某个功能在早期版本中可用而在后期版本中损坏时，这很有帮助。比较可以显示两个版本之间的更改内容。
- 回滚到早期版本。有时，版本之间进行了太多更改，难以确定哪些更改导致程序损坏。版本控制允许开发人员回滚到早期版本并从那里开始。
- 与协作者共享版本。多个开发人员可以同时在同一个程序上工作。每个开发人员都有一个程序副本（不与其他开发人员共享）并改进程序的不同部分（例如添加新功能）。当这些部分准备就绪（功能完成并经过测试）时，开发人员会创建一个新版本并与其他开发人员共享。

版本控制对任何学习编写计算机程序的人都至关重要。编程中错误很常见。版本控制可以帮助管理错误。本书的两位作者多年来一直听到学生说：“我程序的一部分昨天还能用。现在，什么都不能用了。我做了很多更改，我不知道哪个更改导致程序损坏。”如果这些学生使用版本控制，他们可以轻松比较版本并确定哪些更改导致程序损坏。版本控制在创建开源软件中至关重要。许多开源程序由全球分布的人员开发。他们之所以能够协作，是因为他们使用版本控制系统。

### 12.2 git 和 github.com

版本控制系统经历了多代，例如 CVS（并发版本系统）和 SVN（子版本）。目前最流行的版本控制系统之一是 git。git 项目将其描述为：“Git 是一个免费且开源的分布式版本控制系统，旨在以速度和效率处理从小型到非常大的项目。”这句话对 git 有很多含义：

- 免费：任何人可以免费出于任何目的使用 git。
- 开源：源代码可供任何人检查详细信息。对于开源软件，“免费”可能有两种不同的含义：使用自由和无成本。这两者通常，但不总是，同时存在。开源程序可能不花钱，但用户可能无法修改它（有限的自由）。也有可能用户可以修改程序（自由），但必须付费（成本）。对于 git：“免费”既意味着无成本，也意味着自由。
- 分布式：git 不需要中央服务器。相反，它可以在不同的网络配置上运行。
- 从小型到非常大的项目：git 专为小型项目（如学生的作业）以及大型项目（如 Linux）而设计。本书的源代码（C 程序和本书文本的 LaTeX 文件）由 git 管理。
- 速度和效率：与其他版本控制系统相比，git 改进了内部结构和跟踪不同版本的方法。因此，git 在许多任务中速度更快。此外，git 将创建版本与共享版本分开：开发人员即使断开互联网连接也可以创建新版本。稍后，当开发人员连接到互联网时，开发人员可以将新创建的版本与其他开发人员共享。

在 git 中，每个软件项目称为仓库。仓库类似于目录（也称为文件夹），用于存储源代码文件。仓库还保留不同版本的历史记录。如果仓库是开源的，则称为公共仓库：每个人都可以读取该仓库的内容。大多数公共仓库限制谁可以修改内容。闭源仓库称为私有仓库：只有选定的人才能查看内容。

由于 git 是开源且免费的，任何人都可以使用 git 设置版本控制系统。许多云供应商将 git 作为服务提供。在这些服务中，github.com 广泛使用。本书使用 github，因为它提供了许多良好的功能，包括

- 教育组织或课堂使用免费。
- 开源软件（即公共仓库）免费，即使该软件不用于教育。也可以通过支付 github.com 月费使用 github.com 来托管闭源软件（即私有仓库）。
- 与 git 完全兼容。
- 强调社交编码实践：除了代码，github 还可以托管网页和 wiki。用户可以利用许多社交网络功能与其他开发人员交流。
- 良好的安全功能，例如使用 ssh 密钥。

区分 git 和 github.com 很重要。前者（git）是一个可以免费使用的开源工具。软件开发人员可以使用 git 创建自己的版本控制系统。后者（github）是支持 git 版本控制系统的云服务，并具有额外功能。

### 12.3 在 github 上创建仓库

可以通过多种不同的方式创建新仓库。本书从 github.com 创建新仓库。在 github.com 上创建帐户并登录后，您可以在右上角看到一个 + 号。单击此符号并选择“新建仓库”。

github 网站会询问几个问题，例如仓库名称，以及该仓库是公共还是私有。.gitignore 的目的是忽略一些计算机生成的文件，例如目标文件（以 .o 结尾）。这些文件不应由版本控制跟踪，如图 12.1 (a) 所示。图 12.1 (b) 显示了新仓库信息的示例。

![](img/53ef1200f60fbd6d474acc5e9724d107_157_0.png)

图 12.1：(a) 在 github.com 网站右上角，选择“新建仓库”。(b) 输入仓库信息。

此仓库目前有两个文件：.gitignore 和 README.md。可以直接在 github.com 上添加、删除或修改文件。但是，通常在本地计算机上保留仓库副本更方便。在右上角，一个绿色按钮显示“Code”，并显示三个选项，将文件从 github.com 获取到本地计算机。本书使用 SSH（也称为 ssh，安全外壳）。

有必要在本地计算机上设置 ssh 密钥，以便您的计算机和 github.com 可以相互信任。一般来说，互联网上的通信未加密。相比之下，ssh 加密消息。请使用 ssh-keygen 命令创建 ssh 密钥。为了增加安全性，我们建议您使用密码短语保护 SSH 密钥，在下方看到 <ENTER PASSPHRASE HERE> 处。

```
$ ssh-keygen -t rsa -b 2048
Generating public/private rsa key pair.
Enter file in which to save the key (/Users/you/.ssh/id_rsa): you-temp-rsa
Enter passphrase (empty for no passphrase):
Enter same passphrase again: <ENTER PASSPHRASE HERE>
Your identification has been saved in you-temp-rsa
Your public key has been saved in you-temp-rsa.pub
The key fingerprint is:
SHA256:DiFcrNO3Z4Pp1lBqEgxcsyaBZmTiToAyNvA8k you@coltrane.local
```

![](img/53ef1200f60fbd6d474acc5e9724d107_158_0.png)

图 12.2：仓库包含两个文件。将仓库克隆到本地计算机。

密钥的随机艺术图像是：

```
+---[RSA 2048]----+
|    . o++=*ooo|
|   E o =O+o=o |
|    . + o o=.o|
|     * oB.+   |
|    . o o.+ . |
|      o o.    |
|       S .    |
|        .     |
|       .      |
+----[SHA256]--+
```

```
$ cat ~/.ssh/you-temp-rsa.pub
ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDClc/6vnZLglo1iMYKJLGXS
RNIvAhmfYa/Efa+K5O+tPn0SMStwLtgNQg23ZQ9+1Llv/UxW+NPTnZs/2hvUI
EhoJ146mD8c1210AV5kqjxQhZhw2ic9OuDfC9NGcEmv3XJrM*+L3FR4V8x
vEUATsVT0jzyhAqwMG5wAcS2tZYcjFc5RcSwHhYkZu0OZ2Zfngk83cjHGZFc
VNGPJTFBqA0YeeK5SYZehcn1+2DSOEwobPZjQ1Vchh1KP1E0o9k3MTwKhz
yvQnieQwzjHdx5LKB0FDhtLdrbEffPueF8tt5zMvRy31GLxk5r+iABX3K4ID
you@coltrane.local
```

ssh 密钥已创建。您可以使用 cat 命令查看它。以防您好奇，这不是作者的真实 ssh 密钥。本书中显示的所有 ssh 密钥均为无效密钥。

