

```html
<body onload="addEventHandlers();">
<table cellpadding="0" cellspacing="0" class="menubar">
<tbody>
<tr>
<td>
<div id="MenuBar1">
<Books><div id="DropDown1">
<table cellpadding="3" cellspacing="0" class="navbar">
<tbody>
<tr>
<td id="DropDown1_1"><a
href="http://www.example.com"
>Home</a>
</td>
</tr>
<tr>
<td id="DropDown1_2"><a
href="http://www.example.org"
>Products</a>
</td>
</tr>
...
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
<td>
<div id="MenuBar2">
<Tools><div id="DropDown2">
<table cellpadding="3" cellspacing="0" class="navbar">
<tbody>
<tr>
<td id="DropDown2_1"><a
href="http://www.example.com"
>Sockets</a>
</td>
</tr>
...
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
</body>
```

menu。请注意，我实际上在每个菜单栏项 td 内部使用了两个嵌套的 div 元素。外部 div（例如，MenuBar1）将充当内部 div（例如，DropDown1）的包含块。也就是说，我们将使外部 div 成为定位元素（通过向其应用 `position:relative` 样式声明），以便包含下拉菜单的内部 div 可以相对于此外部 div 进行定位。

这些外部和内部 div 元素的样式规则如下：

```
.menubar div { position:relative;
    line-height:1.5em;
    padding:0 0.5em;
    margin:0;
}
.menubar div div { position:absolute;
    top:1.5em; left:0;
    z-index:1;
    display:none }
```

请注意，内部 div（例如，DropDown1）的 top 值与包含菜单栏项文本（例如，“图书”）的外部 div 的 line-height 值相同。因此，下拉菜单将立即出现在菜单栏文本下方。这意味着它将重叠菜单栏的边框，如您仔细查看图 5.21 时所见。菜单栏底部与下拉菜单顶部之间不得有任何空间这一点很重要：请回顾，我们希望当鼠标同时离开菜单栏项及其下拉菜单时，下拉菜单消失，如果两者之间有任何空间，那么当用户尝试从菜单栏项移动到菜单时，下拉菜单可能会消失。因此，这种轻微的重叠优于可能存在的小间隙，如果我们试图更精确地定位下拉菜单，由于样式属性的指定值和实际值之间的差异，可能会出现这种小间隙。

现在我们来开发 JavaScript 事件监听器（以下所有代码都包含在 DropDown.js 文件中）。将使用四个函数：一个用于使下拉菜单可见，一个用于使其再次不可见，以及两个用于在光标移入和移出菜单框时更改其背景颜色。我们将从这两个函数中的前两个开始，它们分别命名为 showDropDown() 和 hideDropDown()。我们将通过在 addEventHandlers() 函数中包含类似下面的初始化代码，将引用这些函数的事件监听器添加到每个菜单栏项的外部 div，该函数在 HTML 文档被浏览器加载后立即调用：

```
var menubar1 = window.document.getElementById("MenuBar1");
menubar1.addEventListener("mouseover", showDropDown, false);
menubar1.addEventListener("mouseout", hideDropDown, false);
```

为方便起见，我们还将内部 div（即包含菜单的那个 div）的引用作为外部 div DOM 对象的属性存储起来，这样我们就不必在外部 div 的子元素中查找这个内部 div 对象了：

```
menuBar1.dropDown = window.document.getElementById("DropDown1");
```

图 5.23 显示了监听器函数本身，以及其中一个函数调用的实用函数。每个监听器的核心很简单：为包含下拉菜单的 div 的 `display` 样式属性指定一个值，以使该菜单可见或不可见。如前所述，初始化代码已将对这个 div 的引用存储在外部 div 对象的 dropDown 属性中，而外部 div 对象是事件的 currentTarget 对象，因为事件监听器是注册在外部 div 上的。因此，实际上，更改菜单的可见性很容易。

```
// mouseover listener for a menu bar item
function showDropDown(event) {
  // If mouse is over a menu bar item, then display
  // the drop-down menu associated with this menu bar item
  // if (event.target == event.currentTarget) {
  var dropDown = event.currentTarget.dropDown;
  dropDown.style.display = "block";
  }
  return;
}
```

```
// mouseout listener for a menu bar item
function hideDropDown(event) {
  // If this menu bar item is not an ancestor of the node to which
  // the mouse is moving, hide the drop-down menu associated with
  // this menu bar item
  if (!ancestorOf(event.currentTarget, event.relatedTarget)) {
  var dropDown = event.currentTarget.dropDown;
  dropDown.style.display = "none";
  }
  return;
}
```

```
// Is ancestorElt an ancestor of descendElt?
// This treats a node as an ancestor of itself.
function ancestorOf(ancestorElt, descendElt) {
  var found;

  // Base cases: descendElt is null or same as ancestorElt
  if (!descendElt) {
  found = false;
  } else if (descendElt === ancestorElt) {
  found = true;
  }

  // Recursive case: check descendElt's parent
  } else {
  found = ancestorOf(ancestorElt, descendElt.parentNode);
  }

  return found;
}
```

图 5.23 与菜单栏项相关的 mouseover 和 mouseout 事件所调用的事件监听器。

然而，每个函数还包含一个 if 语句，事件传播就涉及其中。首先，请注意，只有当鼠标移动到此菜单的菜单栏 div（外部 div 元素）上时，才需要使菜单可见。外部 div 的任何后代元素中的 mouseover 事件都可以忽略，出于效率考虑，最好也应该忽略。showDropDown() 中的 if 语句保证忽略由后代元素生成的 mouseover 事件。如果没有此语句，后代元素中的所有 mouseover 事件都会冒泡到此事件监听器，并导致不必要地更改外部 div 的 display 属性。

hideDropDown() 中的 if 语句使用了实用函数 ancestorOf()，该函数仅在其第一个参数是文档树中第二个参数的祖先时才返回 true。因此，此 if 语句的净效果是：只有当鼠标移动到一个元素（由 relatedTarget 指示）且该元素不是外部 div 元素（即 currentTarget，因为它是注册事件监听器的元素）的后代时，hideDropDown() 才会隐藏下拉菜单。由于此外部 div 的 HTML 内容同时包含菜单栏项和下拉菜单（且不包含其他内容），并且我们希望当鼠标移出这两个实体时隐藏下拉菜单，因此这个简短的测试正好捕捉到了我们想要的效果。您可以尝试不使用事件冒泡来编写下拉菜单，以体会此功能能多大程度地简化事件处理代码。

我们仍然需要两个函数，用于在鼠标移入和移出菜单项时更改其背景颜色。请回顾，在之前的 navbar 示例中，我们使用 highlight() 和 lowlight() 函数来实现此目的，现在可以通过将它们注册为菜单 td 元素的事件监听器来使用相同的函数，如下所示：

```
var dropDown1_1 = window.document.getElementById("DropDown1_1");
dropDown1_1.addEventListener("mouseover", highlight, false);
dropDown1_1.addEventListener("mouseout", lowlight, false);
```

但是，现在我们对事件传播有了更多了解，可以稍微修改这些函数，使我们的菜单系统更高效。例如，我们现在知道，如果鼠标移动到菜单框 td 元素内部的锚元素上，这会为 td 元素生成一个 mouseout 事件，并为 a 元素生成一个 mouseover 事件。在这种情况下，我们的旧代码本应响应 mouseout 使 td 背景变为灰色，然后响应从 a 元素冒泡上来的 mouseover 再次使 td 背景变为银色。这可能没有修改浏览器显示（因为没有净变化，并且浏览器在脚本执行期间可能没有尝试更新其显示），但这仍然不能算作“干净”的代码。我们可以通过再次使用 ancestorOf() 实用程序（参见图 5.24 中的 lowlight()）来避免此问题。具体来说，只有当鼠标移动到不是此 td 元素后代的元素时，菜单 td 元素的背景才会变为灰色。有了此更改，将鼠标移动到 td 内部的元素上不会导致 td 样式的任何变化。

同样，highlight() 的新版本仅在 td 元素的背景颜色尚未更改时才会更改其背景颜色。这意味着来自后代元素的冒泡事件不会导致冗余的样式更改。还要注意，highlight() 函数会停止 mouseover 事件的传播。如果不这样做，该事件将冒泡到

