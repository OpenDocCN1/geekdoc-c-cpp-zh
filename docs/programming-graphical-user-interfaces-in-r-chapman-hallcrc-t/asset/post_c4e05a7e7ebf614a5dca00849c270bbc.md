
silent = TRUE)

if(inherits(out, "try-error")) {
  ## parse error
  add_output(buffer, out, "cmdError")
} else if(inherits(out[[2]], "error")) {
  if(grepl("^end, out[[2]]))) { # a hack here
    add_prompt(buffer, "continue", set_mark = FALSE)
    return()
  } else {
    add_output(buffer, out[[2]]$message, "cmdError")
  }
} else {
  add_output(buffer, out[[2]], "cmdOutput")
}
add_prompt(buffer, "prompt", set_mark = TRUE)
}

We arrange that the eval_cmd command is called when the return key is pressed next. Other key bindings might also be of interest, such as one for tab completion.

```
gSignalConnect(view, "key-release-event",
  f=function(view, event) {
    buffer <- view$getBuffer()
    keyval <- event$getKeyval()
    if(keyval == GDK_Return) {
      cmd <- find_cmd(buffer)
      if(length(cmd) & nchar(cmd) > 0)
        eval_cmd(view, cmd)
    }
  })
```

Finally, we connect moveViewport to the changed signal of the text buffer, so that the view always scrolls to the bottom when the contents of the buffer are modified:

```
scroll_viewport <- function(view, ...) {
  view$scrollToMark(bufferEnd, within.margin = 0)
  return(FALSE)
}
gSignalConnect(buffer, "changed", scroll_viewport, data=view,
  after = TRUE, user.data.first = TRUE)
```

In the traditional WIMP-style GUI, the user executes commands by selecting items from a menu. In GUI terminology, such a command is known as an action. A GUI may provide more than one command for executing a particular action. Menu bars and toolbars are the two most common widgets for organizing application-wide actions. An application also needs to report its status in an unobtrusive way. Thus, a typical application window contains, from top to bottom, a menu bar, a toolbar, a large application-specific region, and a status bar. In this chapter, we will introduce actions, menus, toolbars and status bars and conclude by explaining the mechanisms in GTK+ for conveniently defining and managing actions and associated widgets in a large application.

## 10.1 Actions

GTK+ represents actions with the GtkAction class. A GtkAction can be proxied by widgets like buttons in a GtkMenuBar or GtkToolbar. The gtkAction function is the constructor:

```
action <- gtkAction(name = "ok", label = "_Ok",
tooltip = "An OK button", stock.id = "gtk-ok")
```

The constructor takes arguments name (to refer programmatically to the action), label (the displayed text), tooltip, and stock.id (identifying a stock icon). The command associated with an action is implemented by a callback connected to the activate signal:

```
gSignalConnect(action, "activate",
f = function(action, data) {
print(action$getName())
})
```

An action plays the role of a data model describing a command, while widgets that implement the GtkActivatable interface are the views and

![](img/b954c997605e3b9e63bd4fa3699aae4a_215_0.png)

Figure 10.1: An application window mock-up showing a menu bar, toolbar, and info bar.

controllers. All buttons, menu items, and tool items implement GtkActivatable and thus may serve as action proxies. Actions are connected to widgets through the method setRelatedAction:

```
button <- gtkButton()
button$setRelatedAction(action)
```

Certain aspects of a proxy widget are coordinated through the action. These include sensitivity and visibility, corresponding to the sensitive and visible properties. By default, aesthetic properties such as the label and stock-id are also inherited.

Often, the commands in an application have a natural grouping. It can be convenient to coordinate the sensitivity and visibility of entire groups of actions. GtkActionGroup represents a group of actions. By convention, keyboard accelerators are organized by group, and the accelerator for an action is usually specified upon insertion:

```
group <- gtkActionGroup()
group$addActionsWithAccel(action, "<control>0")
```

In addition to the properties already introduced, an action may have a shorter label for display in a toolbar (short_label), and hints for when to display its label (is_important) and image (always_show_image).

There is a special type of action that has a toggled state: GtkToggleAction. The active property represents the toggle. A further extension is GtkRadioAction, where the toggled state is shared across a list of radio actions, via the group property. Proxy widgets represent toggle and radio actions with controls resembling checkboxes and radio buttons, respectively. Here, we create a toggle action for full-screen mode:

```
full_screen_act <-
  gtkToggleAction("fullscreen", "Full screen",
       "Toggle full screen",
       stock.id = "gtk-fullscreen")
gSignalConnect(full_screen_act, "toggled", function(action) {
  if(full_screen_action['active'])
    window$fullscreen()
  else
    window$unfullscreen()
})
```

We connect to the toggled signal to respond to a change in the action state.

### 10.2 Menus

A menu is a compact, hierarchically organized collection of buttons, each of which may proxy an action listing. Menus listing window-level actions are usually contained within a menu bar at the top of the window or screen. Menus with options specific to a particular GUI element may “pop up” when the user interacts with the element, such as by clicking the right mouse button. Menu bars and pop-up menus can be constructed by appending each menu item and submenu separately, as illustrated below. For menus with more than a few items, we recommend the strategies described in Section 10.5.

### Menu bars

We will first demonstrate the menu bar, leaving the pop-up menu for later. Figure 10.1 shows a realization. The first step is to construct the menu bar itself:

```
menubar <- gtkMenuBar()
```

A menu bar is a special type of container called a menu shell. An instance of GtkMenuShell contains one or more menu items. GtkMenuItem is an implementation of GtkActivatable, so each menu item may proxy an action. Usually, a menu bar consists of multiple instances of the other type of menu shell: the menu. Here, we create a menu object for our “File” menu:

```
file_menu <- gtkMenu()
```

As a menu is not itself a menu item, we first must embed the menu into a menu item, which is labeled with the menu title:

```
file_item <- gtkMenuItemNewWithMnemonic(label = "_File")
file_item$setSubmenu(file_menu)
```

The underscore in the label indicates the key associated with the mnemonic for use when navigating the menu with a keyboard. Finally, we append the item containing the file item to the menu bar:

```
menubar$append(file_item)
```

In addition to append, it is also possible to prepend and insert menu items into a menu shell. As with any container, we can remove a child menu item, although the convention is to desensitize an item, through the sensitive property, when it is not currently relevant.

Next, we populate our file menu with menu items that perform some command. For example, we may desire an open item:

```
open_item <- gtkMenuItemNewWithMnemonic("_Open")
```

This item does not have an associated GtkAction, so we need to implement its activate signal directly:

```
gSignalConnect(open_item, "activate", function(item) {
  file.show(file.choose())
})
```

The item is now ready to be added to the file menu:

```
file_menu$append(open_item)
```

It is recommended, however, that we create menu items that proxy an action. This will facilitate, for example, adding an equivalent toolbar item later. We demonstrate with a “Save” action:

```
save_action <-
  gtkAction("save", "Save", "Save object", "gtk-save")
```

Then the appropriate menu item is generated from the action and added to the file menu:

```
save_item <- save_action$createMenuItem()
file_menu$append(save_item)
```

A simple way to organize menu items, besides grouping into menus, is to insert separators between logical groups of items. Here, we insert a separator item, rendered as a line, to group the open and save commands apart from the rest of the menu:

```
file_menu$append(gtkSeparatorMenuItem())
```

Toggle menu items, i.e., a label next to a checkbox, are also supported. A toggle action will create one implicitly:

```
auto_save_action <- gtkToggleAction("autosave", "Autosave",
                                     "Enable autosave")
auto_save_item <- auto_save_action$createMenuItem()
file_menu$append(auto_save_item)
