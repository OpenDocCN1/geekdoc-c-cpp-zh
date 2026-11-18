
本示例演示了在会话存储中设置和获取键/值对的简单操作。下一个示例将包含错误处理，并展示会话存储在页面间的可用性。

## 初学者示例：

### 从会话存储设置样式

在本示例中，你将为页面访问者提供选择页面背景主题颜色的机会。访问者的选择将存储在会话存储中，并在第二个页面上检索以控制背景颜色。提供了一个主题重置选项，它将从会话存储中移除存储的背景键/值对。以下是本示例中将使用的 removeItem 方法：

```
removeItem(key):
```

这里 key 是要移除的键字符串。

与任何数据存储机制一样，会话存储和本地存储都有大小限制，以保护浏览器和客户端机器。每个浏览器都设置自己的大小限制，但与仅限制为相当小的 4KB 的 cookie 不同，分配给会话存储和本地存储的大小要大得多。在编写本书时，例如，Internet Explorer 9 有一个 10MB 的限制。如果你的脚本尝试为键设置或更新值并达到此上限，将抛出错误。为了防止脚本因该错误而突然结束，你应该将 setItem 方法调用包装在 try-catch 块中。在本示例中，我们将向你展示如果发生此错误如何捕获它。以下步骤和清单 11.2 将允许你创建示例的第 1 页：

- 1. 使用 style、script 和 body 标签创建清单 11.2 中的页面。
- 2. 添加 themeContent 和 themeSettings div，如清单 11.2 中所示，使用相应的 HTML。
- 3. 将 initTheme、setTheme、resetTheme 和 applyTheme 函数添加到你的脚本中。
- 4. 添加 window.addEventListener 语句以触发 initTheme 函数。

## 清单 11.2 在会话存储中设置主题

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>11.2 Theme Selector - Page 1</title>
<style>
#themeContent {
  background-color:#FFF;
  border-style:solid;
  border-width:2px;
}
#themeSettings {
  margin:10px;
}
</style>
<script>
var themeDiv; // output display div
// function to initialize the theme
function initTheme(){
  // set our div reference for output
  themeDiv = document.getElementById('theme');
  // check if our browser supports sessionStorage
  if (window.sessionStorage) {
    // set the button handler
    var btnResetTheme = document.getElementById('resetTheme');
    btnResetTheme.addEventListener('click',resetTheme,false);
    // set the select list change handler
    var selThemeColor = document.getElementById('themeColor');
    selThemeColor.addEventListener('change',setTheme,false);
    // check if we have previously set the theme color
    if (sessionStorage.themeColor) {
      // set the initial theme color
      var themeColor = sessionStorage.getItem('themeColor');
      document.getElementById('themeColor').selected = true;
      applyTheme(themeColor);
    } else {
      themeDiv.innerHTML = 'sessionStorage is not supported.';
    }
  }
  // set the chosen theme
  function setTheme() {
    // retrieve the theme color selected
    var themeColor = document.getElementById('themeColor').value;
    // use our try catch and set the theme color
    try {
      sessionStorage.setItem('themeColor', themeColor);
      applyTheme(themeColor);
    } catch(err) {
      // error code 22 QUOTA_EXCEEDED_ERR says we ran out of space
      if (err.code == QUOTA_EXCEEDED_ERR) {
        themeDiv.innerHTML = 'sessionStorage ran out of memory.';
        // perform any other handling we want to here
      }
    }
  }
  // function to reset the theme color
  function resetTheme() {
    // remove the item from the session storage
    sessionStorage.removeItem('themeColor');
    // reset display
    document.getElementById('default').selected = true;
    document.body.style.backgroundColor = '';
    themeDiv.innerHTML = 'Theme reset.';
  }
  // apply a theme to the page
  function applyTheme(themeColor) {
    document.body.style.backgroundColor = themeColor;
    themeDiv.innerHTML = 'Theme ' + themeColor + ' applied.';
  }
  // initialize our window
  window.addEventListener('load', initTheme, false);
}
</script>
</head>
<body>
<div id="themeContent">
  <div id="themeSettings">
    <div id="page1">Help!
    </div>
    <div id="theme">
      <select id="themeColor">
      <option id="default" value="">Select color...</option>
      <option id="blue" value="blue">Blue</option>
      <option id="red" value="red">Red</option>
      <option id="yellow" value="yellow">Yellow</option>
      <option id="green" value="green">Green</option>
      </select>
      <button id="resetTheme">Reset Theme</button><br><br>
      <div id="theme"></div><br><br>
      <a href="11_3_theme_page_2.html">Go To Page 2</a>
    </div>
  </div>
</body>
</html>
```

在设置第 1 页（即清单 11.2 中的页面）的主题后，你可以通过加载另一个读取存储并使用主题信息来设置正确主题的页面来验证主题是否已存储。使用以下步骤和清单 11.3 创建第 2 页以显示先前选择的主题颜色：

- 1. 基于清单 11.3 创建一个新页面，包含相应的部分。
- 2. 修改两个页面中页面的 a 标签，使其对应你的页面名称，以便你可以在页面之间来回导航。

## 清单 11.3 显示主题 - 第 2 页

```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>11.3 Showing the Theme - Page 2</title>
<style>
#themeContent {
  background-color:#FFF;
  border-style:solid;
  border-width:2px;
}
#themeSettings {
  margin:10px;
}
</style>
<script>
// initialize our page
function init() {
  // retrieve the saved theme color
  var themeColor = sessionStorage.getItem('themeColor');
  applyTheme(themeColor);
}
// apply the theme to the page
function applyTheme(themeColor) {
  document.body.style.backgroundColor = themeColor;
  var themeDiv = document.getElementById('theme');
  themeDiv.innerHTML = themeColor + ' theme.';
}
// initialize the page
window.addEventListener('load', init, false);
</script>
</head>
<body>
<div id='themeContent'>
<div id='themeSettings'>
<h3>Page 2</h3>
<div id='theme'></div>
<br>
<a href='11_2_theme_page_1.html'>Go To Page 1</a>
</div>
</div>
</body>
</html>
```

当第 1 页加载到浏览器中时，页面首先从会话存储中检索当前存储的主题颜色。第一次运行页面时，没有主题，返回值为空，因此主题设置为浏览器的默认值。在后续加载页面时，将检索颜色，将其设置为背景颜色，并将其设置为颜色选择控件中的选定值。

> **注意**
> 要运行涉及会话存储的示例，你需要将页面上传到服务器，而不是在“本地模式”下运行它们。原因是，在本地模式下，某些浏览器会抛出错误，指出该操作不受支持。例如，在 Firefox 中，会抛出“操作不受支持”代码 9 错误。

加载后，访问者可以将下拉列表更改为另一种颜色，这将更改页面背景颜色，并将颜色以主题颜色为键存储在会话存储中。在脚本中，用于存储设置的此 setItem 调用已包装在 try-catch 块中。如果由于大小限制而触发，代码会通知访问者会话存储已满，但当发生此场景时，你可以执行所需的任何操作。设置主题颜色后，访问者可以单击“转到第 2 页”，这将加载第 2 页。由于第 2 页与第 1 页在同一会话中，它也将能够访问在第 1 页上保存的会话存储键/值对。第 2 页随后检索此项并将背景设置为存储的颜色。
