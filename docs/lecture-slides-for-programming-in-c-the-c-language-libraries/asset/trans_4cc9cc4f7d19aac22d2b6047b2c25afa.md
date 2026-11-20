

## Section 10.2

### Git

- Git 是开源分布式（即，去中心化）版本控制系统
- 由 Linus Torvalds 创建
- 开发始于 2005 年，同年晚些时候发布了第一个版本
- 旨在以速度和效率支持从非常小到非常大的各种规模项目
- 可以高效处理非常大量的文件
- 可以高效处理大量的并行分支
- 文件的修订历史建模为有向无环图（DAG）
- 官方网站：https://git-scm.com

- Git 拥有非常庞大的用户基数，并在工业界广泛使用

- 一些使用 Git 的组织包括：

  - 苹果 (https://github.com/apple)
  - eBay (https://github.com/eBay)
  - Facebook (https://github.com/facebook)
  - Google (https://github.com/google)
  - Intel (https://github.com/intel)
  - 微软 (https://github.com/Microsoft)
  - 英伟达 (https://github.com/NVIDIA)
  - Twitter (https://github.com/twitter)

- 一些使用 Git 的项目包括：

  - Linux 内核 (https://github.com/torvalds/linux)
  - Android (https://android-review.googlesource.com)
  - Qt (http://code.qt.io)
  - Gnome (https://git.gnome.org)
  - Eclipse (https://git.eclipse.org)
  - KDE (https://github.com/KDE)
  - FreeDesktop (https://cgit.freedesktop.org)

- 仓库实际上是一个数据库，记录版本控制下目录树中所有文件所有版本的信息。
- 提交只是仓库中特定版本所包含的所有文件的记录（即，快照）。
- 此记录包括每个文件在目录树中的位置以及文件的内容。
- 对于目录树的每个版本，仓库都有一个对应的提交（即，快照）。

- 修订历史可以表示为有向无环图（DAG）。
- 图中的每个节点对应仓库中的一个提交。
- 图中的每条边指向修订历史中紧邻的前一个提交。
- DAG 示例：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2053_0.png)

C1 基于从 C0 更改的内容；
C2 基于从 C1 更改的内容；
C4 基于从 C2 更改的内容；
C6 基于合并 C4 和 C5 的内容；
...

- 单个（master）分支：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2054_0.png)

- master、开发和主题分支：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2054_1.png)

- master 分支：用于发布（高度稳定，经过充分测试）
- 开发分支：用于开发工作（可能不稳定）
- 主题分支：用于高度实验性的工作

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2055_0.png)

### 三种不同类型的数据：

- 工作树：用户正在处理的文件所在的目录层次结构
- 暂存区（也称为暂存区）：暂时标记为要提交的更改存储的位置
- 仓库：用于存储所有数据版本及其关联元数据的数据库

### 对数据的三种基本本地操作：

- 检出：从仓库中将特定版本的数据填充到工作树
- 暂存：将工作树中的更改应用到暂存区
- 提交：将暂存区中的更改应用到仓库

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2056_0.png)

- 克隆：创建远程仓库的副本作为本地仓库

- 在仓库之间传播更改的三种基本操作：

  - 推送：将更改从本地仓库传播到远程仓库
  - 获取：将更改从远程仓库传播到本地仓库而不合并更改
  - 拉取：将更改从远程仓库传播到本地仓库并合并更改

- HEAD 名称是对仓库中当前使用的分支的引用。
- 通常（即，除了分离 HEAD 的情况外），HEAD 指向当前分支。
- 考虑一个只有一个 master 分支和三个提交 C1、C2 和 C3（其中 C3 是最新的）的仓库，当前分支是 master。这将显示如下：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2057_0.png)

- 考虑一个远程仓库，其提交历史如下所示，只有一个分支 `master`。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2058_0.png)

- 克隆上述仓库将产生一个新的本地仓库，其提交历史如下所示，带有（本地）分支 `master` 和远程跟踪分支 `origin/master`。

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2058_1.png)

- 从远程仓库获取的分支称为 **远程跟踪分支**。

- 远程跟踪分支是对远程仓库中提交的引用，用于推送和获取/拉取等操作。

1. 考虑以下只有一个 master 分支的远程仓库：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2059_0.png)

2. 克隆远程仓库会产生一个与远程仓库相同的新本地仓库，但添加了远程跟踪分支 origin/master，如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2059_1.png)

3. 将更改 $A_1$ 提交到本地仓库的 `master` 分支会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2060_0.png)

4. 将更改 $A_2$ 提交到本地仓库的 `master` 分支会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2060_1.png)

5. 另一个用户将更改 B1 和 B2 提交到远程仓库会将远程仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2061_0.png)

6. 从远程仓库获取（到本地仓库）会将本地仓库转换为如下所示：

![](img/da2ec4e77cea642206efbf3f8d9a5caf_2061_1.png)

7. 将 `origin/master` 分支合并到 `master` 分支（在本地仓库中）会将本地仓库转换为如下所示：

8. 推送（从本地仓库）到远程仓库会分别将远程和本地仓库转换为如下所示：

## 提交历史示例：设置远程的命令

```
1   TOP_DIR=`pwd`
2
3   cd $TOP_DIR
4   mkdir remote
5   cd remote
6   git init
7   printf "apple\n" >> fruits.txt
8   git add fruits.txt
9   git commit -m "Added file fruits.txt" # Commit C1
10  printf "banana\n" >> fruits.txt
11  git add fruits.txt
12  git commit -m "Added banana to fruits.txt" # Commit C2
13  git init --bare .git
14  mv .git $TOP_DIR/remote.git
15  cd $TOP_DIR
16  rm -rf remote
```

## 提交历史示例：其余命令

```
1 cd $TOP_DIR
2 git clone remote.git local-1
3
4 cd $TOP_DIR/local-1
5 printf "grape\n" >> fruits.txt
6 git add fruits.txt
7 git commit -m "Added grape to fruits.txt" # Commit A1
8 printf "orange\n" >> fruits.txt
9 git add fruits.txt
10 git commit -m "Added orange to fruits.txt" # Commit A2
11
12 cd $TOP_DIR
13 git clone remote.git local-2
14 cd local-2
15 printf "red\n" >> colors.txt
16 git add colors.txt
17 git commit -m "Added file colors.txt" # Commit B1
18 printf "green\n" >> colors.txt
19 git add colors.txt
20 git commit -m "Added green to colors.txt" # Commit B2
21 git push
22
23 cd $TOP_DIR/local-1
24 git push # ERROR: local repository not up to date
25 git fetch
26 git merge -m "Merged changes." # Commit A3
27 git push
```

- Git 采用三个层级的配置设置，按优先级从高到低依次如下：

1. 本地（即，每个仓库）
2. 全局（即，每个用户）
3. 系统（即，系统范围）

- 配置系统设置可能需要管理员权限。

- 在 Linux 系统上，全局设置通常存储在文件 $HOME/.gitconfig 中。

