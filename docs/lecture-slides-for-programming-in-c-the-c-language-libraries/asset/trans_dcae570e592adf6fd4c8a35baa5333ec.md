

## 跟踪空目录

- `git` 的当前实现不允许跟踪空目录。

- 解决此问题的最佳方法是在目录中创建一个 `.gitignore` 文件，该文件忽略除 `.gitignore` 文件本身之外的所有文件。

- 这样的 `.gitignore` 文件可能如下所示：

```
# First, ignore everything in this directory.
*
# Now, override the preceding rule and force
# the .gitignore file not to be ignored.
!.gitignore
```

- 这不是一个完美的解决方案，因为它要求“空”目录包含一个文件（即一个 `.gitignore` 文件），并且该文件被提交到仓库。

## 第 10.2.2 节
### 与远程相关的命令

- 要列出远程，请使用以下形式的命令：

```
git remote [general_options]
```

- 一些常规选项包括：

| 选项 | 描述 |
|---|---|
| -v | 启用详细模式 |

- 要添加带有关联 URL $url 的远程 $remote，请使用以下形式的命令：

```
git remote add $remote $url
```

- 要删除远程 $remote，请使用以下形式的命令：

```
git remote rm $remote
```

- 要将远程从 $old 重命名为 $new，请使用以下形式的命令：

```
git remote rename $old $new
```

- 要显示远程 $remote 的详细信息，请使用以下形式的命令：

```
git remote [general_options] show $remote
```

## 从另一个仓库获取更改

- 要从远程 $remote（通常默认为 origin）获取更改，请使用以下形式的命令：
  `git fetch [$remote]`

- 获取操作会收集目标分支中不存在于当前分支的任何提交，并将其存储在本地仓库中。

- 执行获取操作始终是安全的，因为不会尝试合并，因此不会出现冲突。

- 通过频繁获取，可以保持本地仓库处于最新状态，而无需被迫合并。

- 要将更改推送到远程 $remote（通常默认为 origin）的分支 $branch（通常默认为当前分支），请使用以下形式的命令：

  `git push [options] [$remote [$branch]]`

- 将新的本地分支推送到远程时，应指定 -u 选项。

- 要仅删除远程 $remote 上的分支 $branch，请使用以下形式的命令：

  `git push --delete origin $branch`

- 如果要删除远程上存在但本地仓库中不存在的分支，则前面的命令很有用。

- 要仅删除远程 $remote 上的标签 $tag，请使用以下形式的命令：

  `git push --delete origin $tag`

- 要推送到默认远程和分支，请键入：

  `git push`

- 要从远程 $remote 的分支 $branch 拉取更改，请使用以下形式的命令：
  `git pull [$remote [$branch]]`
- 要从默认远程和分支拉取，请键入：
  `git pull`
- 拉取大致相当于先获取再合并。
- 拉取会自动合并提交，而不允许先进行审查。
- 出于此原因，有些人建议分别使用获取和合并，而不是执行拉取操作。
- 此外，在某些情况下，使用拉取操作可能会导致不必要的合并提交。

## 合并更改

- 要将分支 `$branch`（通常默认为当前分支的上游分支）的更改合并到当前分支，请使用以下形式的命令：

  `git merge [$branch]`

- 要从默认分支合并，请键入：

  `git merge`

- 请注意，合并方向是从分支 `$branch` 到当前分支。

- 建议在运行 `git merge` 之前确保任何未提交的更改都已提交，以便在发生冲突时降低出现重大困难的可能性。

- 如果发生冲突，将不会执行提交，并且需要手动干预来解决冲突。

## 第 10.2.3 节
### 与分支相关的命令

## 列出、创建和删除分支

- 要列出所有分支，请使用以下形式的命令：
  `git branch [options]`

- 要创建分支 $branch，请使用以下形式的命令：
  `git branch [options] $branch`

- 要删除（本地）分支 $branch，请使用以下形式的命令：
  `git branch [options] -d $branch`

- 一些常用选项包括：

| 选项 | 描述 |
|--------|-------------|
| -a | 列出远程和本地分支 |
| -r | 列出或删除远程分支 |
| -v | 为列出启用详细模式（使用两次以获得更详细的模式） |

- 使用 `git branch` 创建新分支时，不会自动检出（即切换到使用）新分支。

- 要检出（即切换到）分支 $branch，请使用以下形式的命令：

```
git checkout $branch
```

- 检出分支会更改工作树的文件/目录以匹配该分支。

- 如果你对一个或多个文件有本地修改，而这些文件在当前分支和要切换到的分支之间有所不同，则该命令会拒绝切换分支，以保持你的修改在上下文中。

## 第 10.2.4 节
### 与标签相关的命令

- 要列出所有标签，请键入：
  `git tag`
- 要使用名称 $name 为提交 $commit（默认为 HEAD）打标签，请使用以下形式的命令：
  `git tag [options] $name [$commit]`
- 要删除名称为 $name... 的（本地）标签，请使用以下形式的命令：
  `git tag -d $name...`

一些常用选项包括：

| 选项 | 描述 |
|---|---|
| -a | 创建未签名的带注释标签 |

- 要为 master 分支上最近的提交创建带注释的标签 version-1.0，请键入：
  `git tag -a version-1.0 master`
- 要删除标签 version-1.0，请键入：
  `git tag -d version-1.0`

- 要将标签 $tag 推送到远程 $remote，请使用以下形式的命令：

  `git push $remote $tag`

- 要将标签 v1.0 推送到远程 origin，请键入：

  `git push origin v1.0`

## 第 10.2.5 节
### 杂项

- 可以使用裸克隆和镜像推送操作创建整个 Git 仓库（包括所有标签和本地分支）的精确副本

- 要将仓库 $source_repo 复制到（已存在的）远程仓库 $destination_repo（覆盖仓库内容），请使用命令序列：

```
# Create a bare clone of the repository.
git clone --bare $source_repo $bare_dir
# Mirror push to the destination repository.
git -C $bare_dir push --mirror $destination_repo
# Remove the temporary local bare repository.
rm -rf $bare_dir
```

- 要将仓库 $source_repo 复制到本地仓库目录 $destination_dir，只需使用命令执行裸克隆操作：

```
git clone --bare $source_repo $destination_dir
```

- 如果使用 SSH 访问仓库，通常需要提供 SSH 密码短语

- 为了避免每次需要时都输入 SSH 密码短语，可以使用 SSH Agent 缓存密码短语并在需要时提供

- 要启动 SSH Agent 并为私钥文件 $key_file 提供要缓存的密码短语，请使用命令序列：

```
# Start SSH Agent
eval `ssh-agent`
# Provide passphrase for particular key.
ssh-add $key_file
```

- 在 Unix 系统上，SSH 密钥信息通常存储在目录 $HOME/.ssh 中

## 附加说明

- 如果文件是从一个或多个其他文件生成的，则称为派生文件（例如，目标文件是从其对应的源代码文件生成的，PDF 或 PostScript 文件是从其对应的 LATEX 源文件生成的）。

- 不要将派生文件置于版本控制下，因为此类文件完全冗余，并且通常会导致仓库大小显著增加。

- 不要将大型不变数据集置于版本控制下，因为这将大大增加仓库大小而没有任何实际好处（即，由于数据集不变，将永远不会有多个版本需要管理）。

- 避免将敏感信息（例如，密码）置于版本控制下。

- 请记住，从特定提交中删除文件并不会从仓库中删除该文件，因为该文件仍将存在于其他提交中。

