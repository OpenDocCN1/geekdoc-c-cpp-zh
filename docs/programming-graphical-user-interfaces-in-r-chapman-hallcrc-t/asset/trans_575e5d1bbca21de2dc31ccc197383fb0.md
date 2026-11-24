

```
apply(out, 1, all)
})
```

`get_value()` 方法使得提供预览方法以显示子集当前状态变得容易。基本上，我们只需创建想要显示的字符矩阵，然后使用之前定义的 `populate_rectangular_treeview()` 函数。

```
FilterList$methods(
  preview = function() {
    "Preview data frame"
    ind <- get_value()
    if(!any(ind)) {
      message("No matches")
      return()
    }
    ## coerce to character
    m <- DF[ind,]
    for(i in seq_along(m))
      m[,i] <- as.character(m[,i])
    ##
    window <- tktoplevel()
    fr <- ttkframe(window, padding = c(3,3,3,12))
    tkpack(fr, expand = TRUE, fill = "both")
    a <- populate_rectangular_treeview(fr, m)
    tkconfigure(a$frame, width = 400, height = 300)
    tkpack(a$frame, expand = TRUE, fill = "both")
    ##
    button <- ttkbutton(fr, text = "dismiss",
      command=function() tkdestroy(window))
    tkpack(button, anchor = "sw")
    tkwait.window(window)
  }
)
```

要使用这个新类，我们将把它集成到对话框中。所需的基本调用大致如下：

```
window <- tktoplevel()
require(MASS)
filter_list <- FilterList$new(DF = Cars93, parent = window)
```

但在此之前生效，我们需要定义筛选项类。

## 筛选项

如前所述，我们使用 S3 泛型来选择引用类以提供适当的筛选项。这些仍需定义，但我们展示默认选择。

```
newFilterItem <- function(x, nm = deparse(substitute(x)), id,
list_ref) UseMethod("newFilterItem")
```

```
newFilterItem.default <- function(x,nm=deparse(substitute(x)),
                                      id, list_ref) {
  FilterItemNumeric$new(x = x, nm = nm, id = id,
                        list_ref = list_ref)
}
```

筛选项需要生成用于索引的逻辑向量。至少，我们需要几个属性：x 用于存储我们正在考虑的变量的数据；nm 用于存储此变量的名称；id 用于存储此项在筛选列表中存储的位置的 id；以及 list_ref 用于存储对筛选列表的引用。

```
FilterItem <- setRefClass("FilterItem",
  fields = list(
    x = "ANY",
    nm = "character",
    id = "character",
    list_ref = "ANY"
  ))
```

筛选项接口并不复杂。最重要的方法是 get_value，用于返回逻辑变量。该方法由筛选列表同名的 get_value 方法调用。此外，我们在筛选列表中调用项的 make_gui 方法。最后一个方法只是一个 remove 方法，它会回调到项的父筛选列表的 remove 方法。

```
FilterItem$methods(
  initialize = function(...) {
    initFields(...)
    .self
  },
  get_value = function() {
    "Return logical value of length x"
    stop("Must be subclassed")
  },
  remove = function() list_ref$remove(.self),
  make_gui = function(parent, ...) {
    "Set up GUI, including defining widgets"
    remove_button <- ttkbutton(parent, text="remove",
                               command = function() {
                                 .self$remove()
                               })
    tkpack(remove_button, side = "right")
  })
```

有趣的事情发生在子类中。对于数值，我们添加了两个新属性来帮助我们的 get_value 方法：一个用于存储不等式运算符，另一个用于存储用户可以输入的表达式。

```
FilterItemNumeric <- setRefClass("FilterItemNumeric",
contains = "FilterItem",
fields = list(
ineq_variable = "tclVar",
value_variable = "tclVar"
))
```

有了这两个属性，我们的 get_value 方法就变成了拼接表达式然后对其求值的问题。我们在数据框内对其求值，以便 value_variable 可以使用数据框中的变量名。

```
FilterItemNumeric$methods(
get_value = function() {
xpr <- paste(nm, tclvalue(ineq_variable),
tclvalue(value_variable))
eval(parse(text = xpr),
envir = list_ref$DF, parent.frame())
})
```

我们的 GUI 有三个小部件：一个标签、一个用于不等式的组合框，以及一个用于输入值的输入小部件。我们可以简化它，例如使用滑块来滑动可能的值，但使用输入小部件在规范上提供了更多灵活性。我们看到，我们只是将这些小部件打包到传递给方法调用的父级中。

```
FilterItemNumeric$methods(
make_gui = function(parent) {
## standard width for label
label_width <- max(sapply(names(list_ref$DF), nchar))
label <- tklabel(parent, text=nm, width=label_width)
## ineq combo
vals <- c("=", ">", "==", "!=", "<", "<=")
ineq_variable <- tclVar("<")
ineq <- tkcombobox(parent, values = vals,
textvariable = ineq_variable, width = 4)
## entry
value_variable <- tclVar(max(x, na.rm = TRUE))
val <- tkentry(parent, textvariable = value_variable)
##
sapply(list(label, ineq, val), tkpack, side = "left",
padx = 5)
callSuper(parent)
})
```

字符选择类（也用于因子）更为复杂。我们的 get_value 方法基本上是 x %in% cur_vals，其中 cur_vals 是从所有可能值中选择的值。我们可能想在这里使用一组复选框，但当选择超过几个时，这会变得难以管理。我们改为选择表格选择小部件。这会占用垂直屏幕空间。为了避免这种情况，我们使用一个显示当前选定值的按钮，并且可以单击它打开对话框来调整这些值。为了保持这些按钮的一致水平大小，我们在 ellipsize 方法中“ellipsize”按钮的文本。某些图形工具包（但不是 Tk）具有内置的“ellipsize”方法，在使用翻译时控制空间分配时很有用，因为翻译所需的字符数可能差异很大。

对于我们的新子类，我们有四个额外属性：用于选择的树视图、按钮，以及存储可能值和当前选定值的向量。

```
FilterItemCharacter <-
setRefClass("FilterItemCharacter",
           contains = "FilterItem",
           fields = list(
             tr = "tkwm",
             button = "tkwm",
             poss_vals = "character",
             cur_vals = "character"
           ))
```

如前所述，我们的 get_value 方法易于定义：

```
FilterItemCharacter$methods(
  get_value = function() {
    x %in% cur_vals
  }
)
```

主要工作在于下面定义的 select_values_dialog。我们使用以下辅助函数在打开对话框时预设当前选定的值。

```
sel_by_name <- function(tr, nms) {
  all_ind <- as.character(tcl(tr, "children", ""))
  vals <- sapply(all_ind, function(i) {
    as.character(tcl(tr, "item", i, "-values"))
  })
  ind <- names(vals[vals %in% nms])
  sapply(ind, function(i) tcl(tr, "selection", "add", i))
  sapply(setdiff(all_ind, ind),
         function(i) tcl(tr, "selection", "remove", i))
}
```

这里是我们之前提到的便捷方法，通过“ellipsizing”按钮的标签来使按钮大小统一。

5 也可以使用复选框表格，但 tcltk 的 treeview 小部件不直接支持这一点。有胆量的人可以为每一行设置 image 属性，以根据状态显示勾选或未勾选。

```
FilterItemCharacter$methods(ellipsize = function() {
    tmp <- paste(cur_vals, collapse = ", ")
    if((N <- nchar(tmp)) > 50)
        tmp <- sprintf("%s...%s", substr(tmp, 1, 15),
                       substr(tmp, N-11, N))
    sprintf("%s%s", tmp)
})
```

这是用于选择值的主对话框。在这里，通过在单击项目时按住 shift 和 control 键来扩展选择，从而实现多重选择。

```
FilterItemCharacter$methods(
    select_values_dialog = function() {
        window <- tktoplevel()
        fr <- ttkframe(window, padding = c(3,3,12,12))
        tkpack(fr, expand = TRUE, fill = "both")
        tkpack(tklabel(fr,
            text = "Select values by extending selection"))
        ## selection
        m <- matrix(poss_vals)
        colnames(m) <- "Values"
        a <- populate_rectangular_treeview(fr, m)
        tkconfigure(a$str, selectmode = "extended")
        tkconfigure(a$frame, width = 200, height = 300)
        tkpack(a$frame, expand = TRUE, fill = "both")

        sel_by_name(a$str, cur_vals)   # see above

        tkbind(a$str, "<<TreeviewSelect>>", function() {
            ind <- as.character(tcl(a$str, "selection"))
            cur <- sapply(ind, function(i) {
                as.character(tcl(a$str, "item", i, "-values"))
            })
        })
        if(length(cur) == 0)
            cur <- character(0)
        cur_vals <- cur
    })
    ## buttons
    frame_1 <- ttkframe(fr)
    tkpack(frame_1)
    toggle_button <- ttkbutton(frame_1, text="toggle",
        command=function() toggle_sel(a$str))
    set_button <- ttkbutton(frame_1, text = "set",
        command=function() tkdestroy(window))
    sapply(list(toggle_button, set_button), tkpack,
        side = "left", padx = 5)
    ## make modal
```

