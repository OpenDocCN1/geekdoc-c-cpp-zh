

```
<input type="checkbox" name="liked_site" value="yes" /> I really like
your Web site.<br />
<input type="checkbox" name="best_site" value="yes" /> One of the best
Sites I've seen.<br />
<input type="checkbox" name="my_site_sucks" value="yes" /> I sure wish my
site looked as good as yours.<br />
<input type="checkbox" name="am_dense" value="yes" /> I have no taste and
I'm pretty dense, so your site didn't do much for me.<br />
```

在前面的复选框中，第一个复选框的变量名是 "liked_site"，值（如果被选中）是 "yes"。

> 注意 XHTML 要求所有属性都必须有等号后跟一个值。这就是为什么使用 checked="checked" 来表示复选框被选中（而不是仅使用 checked）。此规则适用于您在 HTML 中可能遇到的所有布尔属性（true/false、on/off、yes/no 等等）。

如果您希望在 Web 浏览器渲染表单时复选框默认被选中，请包含 checked 属性。例如，以下代码创建两个复选框，第一个默认被选中：

```
<input type="checkbox" name="website_response[]" value="I really like your Web site." checked="checked" /> I really like your Web site.<br />
<input type="checkbox" name="website_response[]" value="One of the best sites I've seen." /><br />
```

在此示例中，标记为 "I really like your site." 的复选框默认被选中。用户需要单击该复选框以表明对您的网站有其他看法。标记为 "One of the best I've seen." 的复选框一开始是未选中状态，因此用户需要单击它来打开它。未选中的复选框根本不会出现在表单输出中。

如果您想在 JavaScript 中处理复选框对象的值，该对象具有以下四个属性：

- name 是复选框的名称，也是对象名称。
- value 是复选框的“真”值，通常为 on。此值由服务器端程序用于指示复选框是否被选中。在 JavaScript 中，您应改用 checked 属性。
- defaultChecked 是复选框的默认状态，由 HTML 中的 checked 属性分配。
- checked 是当前值。这是一个布尔值：true 表示选中，false 表示未选中。

要操作复选框或使用其值，请使用 checked 属性。例如，以下语句会打开名为 order 的表单中名为 same_address 的复选框：

```
document.order.same_address.checked = true;
```

复选框只有一个方法：click()。该方法模拟对框的单击。它还只有一个事件：onClick，每当单击复选框时都会发生。无论框是打开还是关闭，都会发生这种情况，因此您需要通过 JavaScript 检查 checked 属性以查看实际发生了什么操作。

## 单选按钮

单选按钮（每次只能选择一个选项）的实现几乎与复选框一样简单。单选按钮最简单的用途是用于是/否问题，或在只能选择一名候选人时进行投票。

要创建单选按钮，只需使用 type="radio" 并为每个选项提供其自己的 <input /> 标签。对一组中的所有单选按钮使用相同的名称，但不要使用与复选框一起使用的 []：

```
<input type="radio" name="vote" value="yes" checked="checked" /> Yes<br />
<input type="radio" name="vote" value="no" /> No <br />
```

值可以是您选择的任何名称或代码。如果包含 checked 属性，则该按钮默认被选中。同名的单选按钮最多只能有一个被选中。

在设计表单并在复选框和单选按钮之间进行选择时，问自己：“所问的问题是否只能有一种回答方式？”如果是，请使用单选按钮。

就脚本编写而言，单选按钮与复选框类似，只不过整个组共享一个名称和一个对象。您可以引用单选对象的以下属性：

- name 是单选按钮共有的名称。
- length 是组中单选按钮的数量。

要在 JavaScript 中访问单个按钮，请将单选对象视为数组。按钮从 0 开始索引。每个单独按钮具有以下属性：

- value 是分配给按钮的值。
- defaultChecked 指示 checked 属性的值和按钮的默认状态。
- checked 是当前状态。

注意
单选按钮之所以得名，是因为它们与旧式按钮收音机上的按钮相似。那些按钮使用机械装置，因此当您按下一个按钮时，其他按钮会弹出。

例如，您可以使用以下语句检查 form1 表单中 radio1 组的第一个单选按钮：
document.form1.radio1[0].checked = true;

但是，如果您这样做，请确保根据需要将其他值设置为 false。
这不会自动完成。您可以使用 click() 方法在一步中完成这两项操作。

与复选框一样，单选按钮具有 click() 方法和 onClick 事件处理程序。每个单选按钮可以为此事件有单独的语句。

## 选择列表

滚动列表和下拉选择列表均使用 <select> 标签创建。
您将此标签与 <option> 标签一起使用，如以下示例所示（摘自清单 26.1）：

```html
<select size="3" name="sales">
<option value="Millions, for sure." selected="selected">Millions,
for sure.</option>
<option value="100,000+" (would be Obama's favorite)>100,000+
(would be Obama's favorite)</option>
<option value="Thousands (an under-appreciated classic)">Thousands
(an under-appreciated classic)</option>
<option value="Very few: not banal enough for today's public">Very
few: not banal enough for today's public</option>
<option value="Sell? None. Everyone will download it for free.">Sell?
None. Everyone will download it for free.</option>
</select>
```

除了 <option> 和 </option> 之外，不应在 <select> 和 </select> 标签之间出现任何 HTML 标签。

**提示**
如果省略 size 属性或指定 size="1"，则列表会创建一个下拉选择列表。选择列表不允许多选；它们在逻辑上相当于一组单选按钮。以下示例显示了为问题选择是或否的另一种方式：
```html
<select name="vote">
<option value="yes">Yes</option>
<option value="no">No</option>
</select>
```

与文本输入类型不同，此处的 size 属性决定选择列表中一次显示多少个项目。如果在前面的代码中使用了 size="2"，则只有前两个选项可见，并且列表旁边会出现滚动条，以便用户向下滚动以查看第三个选项。

包含 multiple 属性可让用户一次选择多个选项；selected 属性使选项默认最初被选中。提交表单时，每个选项的 value 属性中指定的文本会随所选选项一起发送。

选择列表的对象是 select 对象。该对象本身具有以下属性：

- name 是选择列表的名称。
- length 是列表中选项的数量。
- options 是选项数组。每个可选选项在此数组中都有一个条目。
- selectedIndex 返回当前选定项目的索引值。您可以使用它轻松检查值。在多选列表中，这指示第一个选定的项目。

options 数组本身只有一个属性 length，用于指示选择的数量。此外，options 数组中的每个项目都有以下属性：

- index 是数组中的索引。
- defaultSelected 指示 selected 属性的状态。
- selected 是选项的当前状态。将此属性设置为 true 会选择该选项。如果在 <select> 标签中包含 multiple 属性，用户可以选择多个选项。
- name 是 name 属性的值。这由服务器使用。
- text 是选项中显示的文本。

select 对象有两个方法——blur() 和 focus()——它们与文本对象的相应方法具有相同的用途。事件处理程序是 onBlur、onFocus 和 onChange，也与其他对象类似。

读取所选项目的值是一个两步过程。您首先使用 selectedIndex 属性，然后使用 value 属性来查找所选选项的值。以下是示例：

```
ind = document.mvForm.choice.selectedIndex;
val = document.mvForm.choice.options[ind].value;
```

这使用 ind 变量存储选定的索引，然后将 val 变量分配给所选选项的值。多选的情况稍微复杂一些；您需要分别测试每个选项的 selected 属性。

注意

您可以动态更改选择列表——例如，在一个列表中选择产品可以控制另一个列表中可用的选项。您还可以从列表中添加和删除选项。

