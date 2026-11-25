

```{r}
my_width <- 7
```
```{r, fig.width=my_width}
plot(cars)
```

下面是一个在代码块选项中使用 if-else 语句的示例：

```{r}
fig_small <- FALSE # change to TRUE for larger figures
width_small <- .4
width_large <- 8
```
```{r, fig.width=if (fig_small) width_small else width_large}
plot(cars)
```

下面还有一个示例，其中仅在所需包可用时才对代码块进行求值（即执行）：

```{r, eval=require('leaflet')}
library(leaflet)
leaflet() %>% addTiles()
```

以防你不知道，require('package') 如果包可用则返回 TRUE（否则返回 FALSE）。

### 11.2 出错时不停止

有时你可能希望故意显示错误（例如，在 R 教程中）。默认情况下，Rmd 文档代码块中的错误会停止 R。如果你想在不停止 R 的情况下显示错误，可以使用代码块选项 error = TRUE，例如，

```{r, error=TRUE}
1 + "a"
```

编译 Rmd 文档后，你将在输出文档中看到错误消息：

Error in 1 + "a": non-numeric argument to binary operator

在 R Markdown 中，error = FALSE 是默认值，这意味着运行代码块时 R 应在出错时停止。

### 11.3 同一图表的多种图形输出格式

在大多数情况下，你可能希望每个图表使用一种图像格式，例如 png 或 pdf。图像格式由代码块选项 dev 控制（即用于渲染图表的图形设备）。该选项可以接受一组设备名称，例如，

```{r, dev=c('png', 'pdf', 'svg', 'tiff')}
plot(cars)
```

输出文档中仅使用第一种格式，但其余格式对应的图像也会生成。当你需要额外提交不同格式的图表时，这很有用（例如，报告中已展示 png 图表，但同时也需要同一图表的 tiff 格式）。

默认情况下，输出文档渲染后通常会删除绘图文件。如需保留这些文件，请参见第 16.5 节。

### 11.4 缓存耗时的代码块

当代码块运行耗时时，你可以考虑通过代码块选项 cache = TRUE 对其进行缓存。开启缓存后，如果该代码块之前已执行过且自那时起代码块内容未发生变化，knitr 将跳过其执行。当你修改代码块（例如，修改代码或代码块选项）时，之前的缓存将自动失效，knitr 会重新缓存该代码块。

对于缓存的代码块，其输出和对象将从之前的运行中自动加载，仿佛该代码块被再次执行。当加载结果的速度远快于计算结果时，缓存通常很有帮助。然而，没有免费的午餐。根据你的使用场景，你可能需要了解缓存（尤其是缓存失效¹）的工作原理，以便充分利用它，而不会对为什么有时 **knitr** 过于频繁地使你的缓存失效，而有时又缺乏足够的失效感到困惑。

缓存最合适的用例是保存并重新加载在代码块中计算耗时过长的 R 对象，且代码没有任何副作用，例如通过 `options()` 更改全局 R 选项（此类更改不会被缓存）。如果代码块有副作用，我们建议不要对其进行缓存。

如前所述，缓存取决于代码块选项。如果你更改任何代码块选项（选项 `include` 除外），缓存将失效。此功能可用于解决一个常见问题。即，当你读取外部数据文件时，可能希望在数据文件更新时使缓存失效。仅使用 `cache = TRUE` 是不够的：

```{r import-data, cache=TRUE}
d <- read.csv('my-precious.csv')
```

1 https://yihui.org/en/2018/06/cache-invalidation/

你必须让 **knitr** 知道数据文件是否已更改。一种方法是添加另一个代码块选项 `cache.extra = file.mtime('myprecious.csv')`，或者更严谨地，`cache.extra = tools::md5sum('myprecious.csv')`。前者意味着如果文件的修改时间已更改，我们需要使缓存失效。后者意味着如果文件内容已被修改，我们会更新缓存。请注意，`cache.extra` 不是内置的 **knitr** 代码块选项。你可以为该选项使用任何其他名称，只要它不与内置选项名称冲突即可。

同样，你可以将缓存与其他信息关联，例如 R 版本（`cache.extra = getRversion()`）、日期（`cache.extra = Sys.Date()`）或操作系统（`cache.extra = Sys.info() ['sysname']`），以便在这些条件变化时能够正确使缓存失效。

我们不建议在文档中全局设置代码块选项 `cache = TRUE`。缓存可能相当棘手。相反，我们建议仅对那些肯定耗时且没有副作用的单个代码块启用缓存。

如果你对 knitr 的缓存设计不满意，当然可以自己缓存对象。下面是一个快速示例：

```
if (file.exists("results.rds")) {
  res <- readRDS("results.rds")
} else {
  res <- compute_it() # a time-consuming function
  saveRDS(res, "results.rds")
}
```

在这种情况下，使缓存失效的唯一（也是简单）方法是删除文件 results.rds。如果你喜欢这种简单的缓存机制，可以使用第 14.9 节中介绍的函数 xfun::cache_rds()。

### 11.5 为多种输出格式缓存代码块

通过代码块选项 cache = TRUE 开启缓存后，knitr 会将代码块中生成的 R 对象写入缓存数据库，以便下次重新加载。缓存数据库的路径由代码块选项 cache.path 决定。默认情况下，R Markdown 为不同的输出格式使用不同的缓存路径，这意味着耗时的代码块会针对每种输出格式完全执行一次。这可能不太方便，但这种默认行为是有原因的：代码块的输出可能取决于特定的输出格式。例如，当你生成一个图表时，如果输出格式是 word_document，图表的输出可能是类似 ![text](path/to/image.png) 的 Markdown 代码；如果输出格式是 html_document，则可能是类似 <img src="path/to/image.png" /> 的 HTML 代码。

当代码块没有任何副作用（例如图表）时，为所有输出格式使用同一缓存数据库是安全的，这可以节省你的时间。例如，当你读取大型数据对象或运行耗时模型时，结果不依赖于输出格式，因此可以使用同一缓存数据库。你可以通过代码块上的代码块选项 cache.path 指定数据库路径，例如，

```{r important-computing, cache=TRUE, cache.path="cache/"}
```

默认情况下，R Markdown 中 cache.path = "INPUT_cache/FORMAT"，其中 INPUT 是输入文件名，FORMAT 是输出格式名称（例如，html、latex 或 docx）。

### 11.6 缓存大型对象

当代码块选项 cache = TRUE 时，缓存的对象会被惰性加载到 R 会话中，这意味着对象只有在代码中实际使用时才会从缓存数据库读取。当文档稍后不需要使用所有对象时，这可以节省一些内存。例如，如果你读取了一个大型数据对象，但在后续分析中只使用其中的子集，则原始数据对象不会从缓存数据库加载：

```{r, read-data, cache=TRUE}
full <- read.csv("HUGE.csv")
rows <- subset(full, price > 100)
# next we only use 'rows'
```

```{r}
plot(rows)
```

但是，当对象过大时，你可能会遇到类似这样的错误：

```
Error in lazyLoadDBinsertVariable(vars[i], ...
long vectors not supported yet: ...
Execution halted
```

如果出现此问题，你可以尝试通过代码块选项 cache.lazy = FALSE 关闭惰性加载。该代码块中的所有对象都会立即加载到内存中。

### 11.7 隐藏代码、文本输出、消息或图表

默认情况下，knitr 显示代码块的所有可能输出，包括源代码、文本输出、消息、警告和图表。你可以使用相应的代码块选项单独隐藏它们。

**隐藏源代码：**

```{r, echo=FALSE}
1 + 1
```

