

tkwm.resizable 函数可用于禁止调整顶级窗口的大小。语法允许约束宽度或高度。以下命令将防止调整顶级窗口的宽度和高度。

```
tkwm.resizable(v, FALSE, FALSE) # width first
```

调整窗口大小时，可以使用 tkwm.minsize 和 tkwm.maxsize 约束最小和最大尺寸。宽高比（width/height）可通过 tkwm.aspect 设置。

对于可调整大小的窗口，可以使用 ttk::sizegrip 小部件添加一个可视区域（通常是右下角），供用户用鼠标抓取以调整窗口大小。在某些操作系统（例如 Mac OS X）上，这些由窗口管理器自动添加。

### Dialog windows

对于对话框，一个顶级窗口可以与另一个顶级窗口相关联。函数 tkwm.transient 允许将其第二个参数指定为主窗口（参见示例 18.1）。新窗口将镜像主窗口的状态，包括主窗口被撤销的情况。

对于某些对话框，可能不希望窗口管理器用标题栏等装饰窗口。命令 tktoplevel wm overrideredirect logical 接受一个逻辑值，指示窗口是否应被装饰。并非所有窗口管理器都遵循此设置。

### Bindings

顶级窗口的绑定会向下传播到所有子小部件。如果希望为所有子项使用相同的绑定，则只需为顶级窗口指定一次（参见第 17.4 节，其中键盘快捷键以这种方式定义）。

tkwm.protocol 函数（而非 tkbind）用于将命令分配给窗口管理器事件，最常见的是用户单击窗口装饰上的关闭按钮时的删除事件。顶级窗口可以通过 tkdestroy 函数或用户单击正确的窗口装饰来移除。单击窗口装饰时，窗口管理器会发出 "WM_DELETE_WINDOW" 事件。要绑定此事件，使用形式为 tkwm.protocol(win, "WM_DELETE_WINDOW", callback) 的命令。

例如，如果 window 是顶级窗口，entry 是文本输入小部件（参见第 20.2 节中的 tktext），则以下代码片段将在关闭窗口前检查文本小部件是否已修改。这使用了第 19.1 节中描述的模态消息框。

```
tkwm.protocol(window, "WM_DELETE_WINDOW", function() {
  modified <- tcl(entry, "edit", "modified")
  if(as.logical(modified)) {
    response <-
      tkmessageBox(icon = "question",
                   message = "Really close?",
                   detail = "Changes need to be saved",
                   type = "yesno",
                   parent = window)
    if(as.character(response) == "no")
      return()
  }
  tkdestroy(window)       # otherwise close
})
```

### Example 18.1: A window constructor

此示例展示了顶级窗口的一个可能构造函数，允许传入一些有用选项。我们使用即将介绍的 tkframe 构造函数和 tkpack 命令。

```
newWindow <- function(title, command, parent,
                      width, height) {
  window <- tktoplevel(window)

  if(!missing(title)) tkwm.title(window, title)

  if(!missing(command)) {
    tkwm.protocol(window, "WM_DELETE_WINDOW", function() {
      if(command()) # command returns logical
        tkdestroy(window)
    })
  }

  if(!missing(parent)) {
    parent_window <- tkwinfo("top-level", parent)
    if(as.logical(tkwinfo("viewable", parent_window))) {
      tkwm.transient(window, parent)
    }
  }

  if(!missing(width)) tkconfigure(window, width = width)
  if(!missing(height)) tkconfigure(window, height = height)

  window_system <- tclvalue(tcl("tk", "windowingsystem"))
  if(window_system == "aqua") {
    frame <- ttkframe(window, padding = c(3,3,12,12))
  } else {
    int_frame <- ttkframe(window, padding = 0)
    tkpack(int_frame, expand = TRUE, fill = "both")
    frame <- ttkframe(int_frame, padding = c(3,3,12,0))
  }
  sizegrip <- tksizegrip(int_frame)
  tkpack(sizegrip, side = "bottom", anchor = "se")
}
tkpack(frame, expand = TRUE, fill = "both", side = "top")
return(frame)
}
```

## 18.2 Frames

ttkframe 构造函数生成一个可主题化的容器，可用于在 GUI 中组织可见组件。如前所述，出于主题原因，它通常是顶级窗口中首先打包的内容。

选项包括 width 和 height 以设置请求大小。padding 选项可用于在边框和后续子项之间留出空间。框架可以装饰。使用 borderwidth 选项指定给定宽度的框架周围边框，并使用 relief 设置边框样式。relief 的值从（默认值）"flat"、"groove"、"raised"、"ridge"、"solid" 和 "sunken" 中选择。

### Label frames

tklabelframe 构造函数生成一个带有可选标签的框架，可用于区分和组织 GUI 组件。标签通过 text 选项设置。其位置由 labelanchor 选项确定，该选项采用罗盘方向标记的值（n、e、w、s 的组合）。默认值取决于主题，但通常为 "nw"（左上角）。

### Separators

作为边框的替代方案，可以使用 ttkseparator 小部件在 GUI 中放置一条单线以分隔区域。唯一的小部件特定选项是 orient，其值为 "horizontal"（默认值）或 "vertical"。将此小部件添加到容器时，必须指示其拉伸，如下一节所述。

## 18.3 Geometry managers

Tcl 使用几何管理器将子组件放置在其父窗口中。有三种此类管理器，但我们仅描述其中两种，将较低级别的 place 命令留给官方文档。使用几何管理器可让 Tk 在调整窗口大小时快速重新分配 GUI 组件的空间。tkpack 函数将以盒状方式将子项放置到其父项中。文中已展示了几个使用嵌套盒子构建相当灵活布局的示例。示例 18.4 将再次说明这一点。当需要同时对子组件进行水平和垂直对齐时，可以使用 tkgrid 函数来管理组件。1

GUI 可以混合使用 pack 和 grid 来管理子组件，但小部件层次结构中所有直接兄弟项必须以相同方式管理。混合使用两者通常会导致 R 会话锁定。

### Pack

我们已说明如何使用 tkpack 来管理子组件在其父项中的显示方式。基本用法 tkpack(child) 将从上到下打包子组件。有许多选项可用于调整此默认行为。

side 选项可采用 "left"、"right"、"top"（默认值）或 "bottom" 的值，以调整子项的放置位置。与 GTK+ 或 Qt 不同，后者盒子仅向一个方向打包，这些可以混合搭配，但通常坚持只使用一个方向，并通过嵌套框架来提供额外灵活性。

### before, after

before 和 after 选项可用于在另一个组件之前或之后放置子项。用法如 tkpack(child1, after = child2)。对象 child2 可以是 R 对象或其 ID。

### forget

子组件可以通过 tkpack forget 子命令或便捷函数 tkpack.forget 被窗口管理器“遗忘”，即取消映射但不销毁它们。示例 20.5 展示了用法。以这种方式移除子组件后，可以使用几何管理器将其重新放置到 GUI 中。

### Introspection

tkpack slaves 子命令将返回打包到框架中的子组件列表。通过 as.character 将这些返回值强制转换为字符将生成子组件的 ID。tkpack info 子命令将提供子项的打包信息。

以下命令进行了说明，其中展示了如何实现滚动条效果，单词向左滚动。

```
window <- tktoplevel()
frame <- ttkframe(window, padding = c(3,3,12,12))
```

