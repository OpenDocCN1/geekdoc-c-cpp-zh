

| 变量 | 描述 |
| --- | --- |
| `core.askPass` | 用于输入用户名和密码凭据的程序 |
| `core.editor` | 用于编辑的程序 |
| `core.pager` | 用于分页输出的程序 |
| `credential.helper` | 当需要用户名或密码凭据时要调用的外部程序 |
| `user.name` | 用户的全名 |
| `user.email` | 用户的电子邮件地址 |
| `web.browser` | 用于浏览网页的程序 |

## 配置用户信息

要全局设置用户名为“John Doe”，请键入：
`git config --global user.name "John Doe"`

要全局设置电子邮件地址为“jdoe@gmail.com”，请键入：
`git config --global user.email jdoe@gmail.com`

要列出所有系统、全局和局部变量，请键入：
`git config -l`

要仅列出全局变量，请键入：
`git config --global -l`

要仅列出当前仓库的局部（即每个仓库）变量，请键入：
`git config --local -l`

## 配置用户凭据相关信息

- 要启用用户凭据的全局缓存 1 小时（即 3600 秒），请键入：

```
git config --global \
credential.helper 'cache --timeout=3600'
```

- 要禁用所有用户凭据缓存（即系统、全局和仓库级别）并清除任何缓存值，请键入：

```
git config --unset credential.helper
git config --global --unset credential.helper
git config --system --unset credential.helper
git credential-cache exit
```

- 要确保提示输入用户凭据使用标准输入/输出（而不是，例如，弹出窗口），请键入：

```
git config --unset core.askPass
git config --global --unset core.askPass
git config --system --unset core.askPass
unset GIT_ASKPASS
unset SSH_ASKPASS
```

## 创建空仓库

- 要创建空仓库，请使用形式如下的命令：
  `git init [$directory]`

- 如果未指定 `$directory`，则默认为当前目录。

- 仓库在目录 `$directory` 中创建。

- 如果 `$directory` 已经包含一个仓库，则该仓库将被重新初始化（以非破坏性方式）。

- Git 用于在内部维护仓库状态的所有信息都存储在工作树顶级目录中名为 `.git` 的目录中。

- 要在目录 `hello`（当前不存在）中创建新仓库，请键入：
  `git init hello`

要克隆仓库 `$repository`，请使用形式如下的命令：
`git clone [options] $repository [$directory]`

如果未指定 `$directory`，则默认为从 `$repository` 派生的值。

克隆的仓库放置在目录 `$directory` 中。

仓库指定符 `$repository` 可以是 URL（用于通过网络服务器访问的仓库）或目录（用于通过本地文件系统访问的仓库）。

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| `-b $branch` | 克隆后，检出分支 `$branch` |

要将与 URL `https://github.com/uvic-aurora/hello-world.git` 关联的仓库克隆到目录 `hello-world`，请键入：
`git clone \
https://github.com/uvic-aurora/hello-world.git \
hello-world`

- 要将文件/目录 `$path`... 添加到索引中（即，标记为稍后提交），请使用形式如下的命令：
  `git add $path...`

- 运行 `git add` 命令时 `$path`... 的内容会被暂存；对这些内容的后续更改不会自动暂存。

- 当暂存目录时，其下包含的所有目录和文件都会被暂存（即，暂存是递归的）。

- 要防止目录中的某些文件/目录被暂存，可以将其列在该目录中的 `.gitignore` 文件中。

- 要将文件 `README` 和 `LICENSE` 添加到索引中，请键入：
  `git add README LICENSE`

- 要将目录 `src`（及其下的所有内容）添加到索引中，请键入：
  `git add src`

- 要从索引中删除所有更改，请键入：
  `git reset`

- 要从索引中删除文件/目录 $path...，请使用形式如下的命令：
  `git reset $path...`

- 要撤销命令“git add README LICENSE”的效果，请键入：
  `git reset README LICENSE`

- 要撤销命令“git add README”的效果，请键入：
  `git reset README`

## 重命名文件

- 要将文件/目录 $source 移动到 $destination，请使用形式如下的命令：
  `git mv [options] $source $destination`

- 要将多个文件 $s_1, $s_2, ..., $s_n 移动到目录 $destination_directory，请使用形式如下的命令：
  `git mv [options] $s_1 $s_2 ... $s_n \
  $destination_directory`

- 一些常用选项包括：

| 选项 | 描述 |
|--------|-------------|
| -f | 即使目标存在也强制移动 |

- 要将文件 README 重命名为 README.old，请键入：
  `git mv README README.old`

- 要将文件 hello.cpp 和 goodbye.cpp 移动到目录 src，请键入：
  `git mv hello.cpp goodbye.cpp src`

## 删除文件

要从工作树和索引中删除文件/目录 $path...，请使用形式如下的命令：

```
git rm [options] $path...
```

一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| -f | 覆盖最新检查 |
| -r | 如果给定路径是目录，则递归删除其下的文件 |

要从工作树和索引中删除目录 src 及其下的所有文件和目录，请键入：

```
git rm -r src
```

要从工作树和索引中删除文件 README 和 LICENSE，请键入：

```
git rm README LICENSE
```

- 要提交所有暂存的更改，请使用形式如下的命令：

```
git commit [options]
```

- 一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 自动暂存任何已修改或已删除的文件 |
| -m $message | 将消息设置为 $message |

- 要使用消息“Fixed overflow bug”提交所有暂存的更改，请键入：

```
git commit -m "Fixed overflow bug"
```

- 要使用消息“Fixed overflow bug”提交所有暂存的更改，并自动暂存任何已修改或已删除的文件，请键入：

```
git commit -a -m "Fixed overflow bug"
```

- 要显示工作树的状态，请使用形式如下的命令：
  `git [options] status`

- 一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| --long | 以长格式输出（默认） |
| --short | 以短格式输出 |

- 此命令显示的信息包括：

  - 索引与当前 HEAD 提交之间有差异的路径（即，文件和目录）（即，运行 `git commit` 时会提交的内容）
  - 工作树与索引之间有差异的路径以及 Git 未跟踪的路径（即，在 `git commit` 之前运行 `git add` 时可能提交的内容）

- 要以长形式显示工作树的状态，请键入：
  `git status`

- 要显示文件/目录 `$path...` 的提交历史，请使用形式如下的命令：
  `git log [options] [$path...]`

- 如果未指定 `$path...`，则默认为所有文件和目录。

- 一些常用选项包括：

| 选项 | 描述 |
| :--- | :--- |
| `--since $date` | 选择晚于日期 $date 的提交 |
| `--until $date` | 选择早于日期 $date 的提交 |
| `-$n` | 选择最后 $n$ 个提交 |
| `-S $pattern` | 选择添加/删除与模式 $pattern 匹配的字符串的提交 |
| `--graph` | 绘制提交历史的文本图 |
| `--all` | 考虑所有分支/远程仓库/标签 |
| `--grep $pattern` | 仅选择消息与 $pattern 匹配的提交 |

- 要显示自 2016-01-01 以来文件 `README` 的提交历史，请键入：
  `git log --since 2016-01-01 README`

- 要显示 2014-01-01 至 2014-12-31 之间所有文件的提交历史，请键入：
  `git log --since 2014-01-01 --until 2014-12-31`

- 要以文本图显示所有分支中所有文件的提交历史，请键入：
  `git log --all --graph`

