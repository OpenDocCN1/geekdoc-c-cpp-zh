

- method — 发送 HTTP 请求的类型，通常为 "get" 或 "post"；等同于 HTML method 属性。
- name — 表单的名称；等同于 HTML name 属性。
- reset() — 将所有表单字段重置为默认值。
- submit() — 提交表单。
- target — 用于发送请求和接收响应的窗口名称；等同于 HTML target 属性。

可以通过多种不同的方式获取对 <form> 元素的引用。最常见的方式是将其视为其他任何元素并分配 id 属性，从而允许使用 getElementById()，如下示例所示：

```
var form = document.getElementById("form1");
```

页面上的所有表单也可以从 document.forms 集合中检索。此集合中的每个表单都可以通过数字索引和名称访问，如下示例所示：

```
var firstForm = document.forms[0]; //get the first form in the page
var myForm = document.forms["form2"]; //get the form with a name of "form2"
```

较旧的浏览器，或具有严格向后兼容性的浏览器，还会将每个带有名称的表单作为 document 对象的属性添加进去。例如，名为 "form2" 的表单可以通过 document.form2 访问。不推荐这种方法，因为它容易出错，并且未来可能会从浏览器中移除。

请注意，表单可以同时拥有 id 和 name，且这两个值不必相同。

## 提交表单

当用户与提交按钮或图像按钮交互时，会提交表单。提交按钮通过使用 <input> 元素或 type 属性为 "submit" 的 <button> 元素定义，而图像按钮通过使用 type 属性为 "image" 的 <input> 元素定义。单击以下任何内容时，都会提交按钮所在的表单：

```
<!-- generic submit button -->
<input type="submit" value="Submit Form">

<!-- custom submit button -->
<button type="submit">Submit</button>

<!-- image button -->
<input type="image" src="graphic.gif">
```

如果这些按钮类型之一位于带有提交按钮的表单中，则在表单控件获得焦点时按键盘上的 Enter 键也会提交表单。（唯一的例外是 textarea，在其中按 Enter 会创建新行文本。）请注意，没有提交按钮的表单在按下 Enter 键时不会被提交。

以这种方式提交表单时，`submit` 事件会在请求发送到服务器之前立即触发。这为你提供了验证表单数据并决定是否允许表单提交发生的机会。阻止事件的默认行为会取消表单提交。例如，以下代码可防止表单被提交：

```
var form = document.getElementById("myForm");
EventUtil.addHandler(form, "submit", function(event) {
    //get event object
    event = EventUtil.getEvent(event);

    //prevent form submission
    EventUtil.preventDefault(event);
});
```

此代码使用上一章中的 `EventUtil` 对象来提供跨浏览器事件处理。`preventDefault()` 方法可阻止表单被提交。通常，当表单中的数据无效且不应发送到服务器时，会使用此功能。

可以通过从 JavaScript 调用 `submit()` 方法以编程方式提交表单。可以随时调用此方法来提交表单，并且表单中不需要存在提交按钮即可正常工作。以下是一个示例：

```
var form = document.getElementById("myForm");

//submit the form
form.submit();
```

通过 `submit()` 提交表单时，不会触发 `submit` 事件，因此请务必在调用该方法之前进行数据验证。

表单提交中最大的问题之一是重复提交表单的可能性。当用户觉得似乎没有任何反应时，有时会变得不耐烦，并可能多次单击提交按钮。结果可能是令人恼火的（因为服务器会处理重复请求）或具有破坏性的（如果用户正在尝试购买并最终下了多个订单）。解决此问题的方法基本有两种：表单提交后禁用提交按钮，或使用 `onsubmit` 事件处理程序取消任何进一步的表单提交。

## 重置表单

当用户单击重置按钮时，会重置表单。重置按钮是使用带有 `type` 属性为 "reset" 的 `<input>` 或 `<button>` 元素创建的，如下示例所示：

```
<!-- generic reset button -->
<input type="reset" value="Reset Form">

<!-- custom reset button -->
<button type="reset">Reset Form</button>
```

这两个按钮中的任何一个都会重置表单。重置表单时，所有表单字段都会恢复为页面首次呈现时的值。如果字段最初为空白，则会再次变为空白；而带有默认值的字段会恢复为该值。

当用户单击重置按钮重置表单时，会触发 reset 事件。此事件为你提供了在必要时取消重置的机会。例如，以下代码可防止表单被重置：

```
var form = document.getElementById("myForm");
EventUtil.addHandler(form, "reset", function(event) {
    //get event object
    event = EventUtil.getEvent(event);
    //prevent form reset
    EventUtil.preventDefault(event);
});
```

与表单提交类似，可以通过 JavaScript 使用 reset() 方法来重置表单，如下示例所示：

```
var form = document.getElementById("myForm");
//reset the form
form.reset();
```

与 submit() 方法的功能不同，reset() 会触发 reset 事件，就像单击了重置按钮一样。

![](img/aa3758c8bb399783ef1ddf650540c2c3_555_0.png)

## 表单字段

可以使用原生 DOM 方法以访问页面上任何其他元素的相同方式访问表单元素。此外，所有表单元素都是每个表单的 elements 集合的一部分。elements 集合是对表单中所有表单字段的引用的有序列表，包括所有 <input>、<textarea>、<button>、<select> 和 <fieldset> 元素。每个表单字段在 elements 集合中出现的顺序与其在标记中出现的顺序相同，并按位置和名称编制索引。以下是一些示例：

```javascript
var form = document.getElementById("form1");
// get the first field in the form
var field1 = form.elements[0];
//get the field named "textbox1"
var field2 = form.elements["textbox1"];
// get the number of fields
var fieldCount = form.elements.length;
```

如果多个表单控件使用同一个名称（例如单选按钮的情况），则会返回一个包含所有带有该名称的元素的 HTMLCollection。例如，请考虑以下 HTML 片段：

```html
<form method="post" id="myForm">
    <ul>
        <li><input type="radio" name="color" value="red">Red</li>
        <li><input type="radio" name="color" value="green">Green</li>
        <li><input type="radio" name="color" value="blue">Blue</li>
    </ul>
</form>
```

此 HTML 中的表单有三个名称均为 "color" 的单选控件，这将这些字段关联在一起。访问 elements["color"] 时，会返回一个包含所有三个元素的 NodeList；但是访问 elements[0] 时，只会返回第一个元素。请考虑以下示例：

```javascript
var form = document.getElementById("myForm");
var colorFields = form.elements["color"];
alert(colorFields.length); //3

var firstColorField = colorFields[0];
var firstFormField = form.elements[0];
alert(firstColorField === firstFormField); //true
```

此代码显示，通过 form.elements[0] 访问的第一个表单字段与 form.elements["color"] 中包含的第一个元素相同。

> 还可以将元素作为表单的属性来访问，例如使用 form[0] 获取第一个表单字段，使用 form["color"] 获取命名字段。这些属性始终返回与 elements 集合中的等效项相同的内容。此方法是为与旧版浏览器保持向后兼容性而提供的，应尽可能避免使用，而应改用 elements。

