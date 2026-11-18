

```
function setErrorMessages(formControl) {
    var validityState_object = formControl.validity;
    if (validityState_object.valueMissing) {
        formControl.setCustomValidity('Please set an age
    (required)');
    } else if (validityState_object.rangeUnderflow) {
        formControl.setCustomValidity('You're too young');
    } else if (validityState_object.rangeOverflow) {
        formControl.setCustomValidity('You're too old');
    } else if (validityState_object.stepMismatch) {
        formControl.setCustomValidity('Counting half
    birthdays?');
    } else {
        // if valid, must set falsy value or will always error
        formControl.setCustomValidity('');
    }
}
```

遗憾的是，虽然你可以更改消息的内容，但目前你只能接受其外观，至少暂时如此。

## URLs

url 输入（type="url"）用于指定网址。与 email 类似，它会显示为普通文本字段。在许多触摸屏上，显示的屏幕键盘将针对网址输入进行优化，包含正斜杠（/）和 ".com" 快捷键。

让我们更新注册表单以使用 url 输入类型：

```
<label for="url">My website is located at:</label>
<input type="url" id="url" name="url">
```

## Validation of URLs

从 Internet Explorer 10 开始的所有现代浏览器都支持 url 输入类型，如果值不以协议开头，则将输入报告为无效。仅验证 URL 的一般协议格式，因此，例如，q://example.xyz 将被视为有效，尽管 q:// 不是真实协议，.xyz 也不是真实顶级域。如果你希望输入的值符合更具体的格式，请在标签（或占位符）中提供信息以告知用户，并使用 pattern 属性确保其正确，如前所述。

## Telephone Numbers

对于电话号码，请使用 tel 输入类型（type="tel"）。与 url 和 email 类型不同，tel 类型不强制执行特定语法或模式。字母和数字——实际上，除换行符或回车符之外的任何字符——都是有效的。这样做有充分理由：世界各国的有效电话号码长度和标点各不相同，因此不可能指定单一格式作为标准。例如，在美国，+1(415)555-1212 和 415.555.1212 同样易于理解，但公司也可能在电话号码中使用字母，例如 (800)CALL-NOW。

你可以通过包含正确语法的占位符，或在输入后附带示例注释来鼓励特定格式。此外，你可以使用 pattern 属性来规定格式。随 pattern 属性包含 title 以提供提示，并改进原生验证错误消息的用户体验。你还可以使用 setCustomValidity 方法来提供更具信息量的客户端验证。

使用 tel 输入类型时，动态触摸键盘通常会显示电话键盘，包括星号和井号键。你可以将 tel 用于不仅仅是电话号码。例如，它很可能是社会安全号码表单输入的最佳键盘。

## Numbers

number 类型（type="number"）提供用于输入数字的字段。通常，这是一个微调框，你可以在其中输入数字，或单击原生浏览器微调 UI 中的上/下箭头来选择数字。

让我们将数量字段更改为使用 number 输入类型：

```
<label for="quantity">I would like to receive <input type="number" min="1" name="quantity" id="quantity"> copies of <cite>The HTML5 Herald</cite></label>
```

图 4.8 显示了在 Opera 中的效果。

![](img/2b138c20966528ff3745bbe6412f8a7f_113_0.png)

图 4.8. Opera 中的 number 输入

在许多触摸屏设备上，聚焦到 number 输入类型时会弹出数字触摸键盘（而不是全键盘）。

number 输入具有 min、max 和 step 属性，用于指定允许的最小值、最大值和增量值。如果省略 step，则默认为 1。如果要允许浮点值，必须指定浮点 step，例如 0.1 或关键字 any 以允许任何值。请注意，某些浏览器会为受限数字最小化 number 表单字段的宽度。例如，min="0" max="10" step="1" 不需要像 step="any" 那么宽，后者允许用户输入圆周率的完整值。

## 谨慎使用 number

有时你可能会想使用 number，但实际上另一种输入类型更合适。例如，街道地址应该是数字，这看起来似乎合理。但仔细想想：你想一直点击微调框直到 341547 吗？更重要的是，许多街道号码包含非数字部分：例如 24% 或 36B，这两者都不适用于 number 输入类型。

此外，账户号码可能是字母和数字的混合，或包含连字符。如果你知道数字的模式，请使用 pattern 属性。请记住，如果范围很广或数字可能包含非数字字符且字段为必填项，则不要使用 number。如果字段是可选的，你可能仍然想使用 number，或者使用 tel 以便在触摸屏设备上默认提示数字或电话键盘。

## Ranges

range 输入类型（type="range"）显示滑块控件。与 number 类型一样，它允许 min、max 和 step 属性。根据规范，number 和 range 的区别在于，range 中数字的精确值并不重要。它非常适合需要不精确数字的输入；例如，客户满意度调查要求客户对所获得服务的各个方面进行评分。

让我们将注册表单更改为使用 range 输入类型。我们将创建一个字段，要求用户在 1 到 10 的范围内评价其 HTML5 知识水平：

```
<label for="rating">On a scale of 1 to 10, my knowledge of HTML5
is:</label>
<input name="rating" type="range" min="1" max="10" step="1">
```

图 4.9 显示了此输入类型在 Safari 中的外观。在此情况下，step 属性不是必需的，因为它默认为 1。step 的负值会通过使滑块在 Firefox 中无法移动来破坏 range。

![](img/2b138c20966528ff3745bbe6412f8a7f_114_0.png)

图 4.9. Safari 中的 range 输入类型

range 的默认值是滑块的中点——换句话说，介于最小值和最大值之间。包含带有关联 datalist 的 list 属性可在滑块路径上创建小缺口，以显示建议值的位置。

规范允许反向滑块（值从右到左），如果指定的最大值小于最小值；但是，目前没有浏览器支持此功能。此外，规范允许通过包含 multiple 属性来使用两个滑块。没有浏览器支持此功能。

range 从 Firefox 23、Android 4.2 和 Internet Explorer 10 开始在所有浏览器中受支持。range 输入类型上的 list 支持目前仅在 Chrome 20+、Opera 和 Internet Explorer 10+ 中可用。

## Colors

color 输入类型（type="color"）为用户提供颜色选择器——或者至少在某些浏览器中如此，包括 BlackBerry 10、Firefox 29+、桌面版 Safari 8+、Chrome、Opera 和 Android 4.4。iOS 8 的 WebKit 和 Internet Explorer 11 尚未支持 color 输入类型。颜色选择器返回小写十六进制 RGB 颜色值，例如 #ff3300，默认值为 #000000（黑色）。

如果要使用 color 输入，请提供占位符文本，指示需要十六进制 RGB 颜色格式，并使用 pattern 属性将输入限制为仅有效的十六进制颜色值。

我们在表单中不使用 color，但如果使用，它看起来会大致如下：

```html
<label for="clr">Color: </label>
<input id="clr" name="clr" type="color" placeholder="#ffffff"
pattern="#(?:[0-9A-Fa-f]{6})">
```

生成的颜色选择器如图 4.10 所示。单击“其他...”按钮会弹出完整的颜色轮，允许用户选择任何十六进制颜色值。如果你需要其他颜色，请使用带有关联 datalist 的 list 属性来定义你想要建议的每种颜色作为单独选项。目前仅在 Blink 浏览器中受支持。

