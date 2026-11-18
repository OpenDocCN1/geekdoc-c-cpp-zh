

## 表单和控件元素

| 元素 | 描述 | 内容模型 | 属性 |
|---|---|---|---|
| form | 创建包含用户输入字段的页面区域，并将这些字段分组以进行处理 | flow | action, method, enctype |
| fieldset | 标记表单的一个部分，带有可选标题 | flow, legend | form, disabled |
| legend | 表示其包含的 fieldset 元素的标题 | phrasing | |
| label | 表示用户输入元素或控件的标签 | phrasing | form, for |
| input | 在表单元素中创建用户输入字段 | empty | type, value, disabled, size, required, hidden, list |
| button | 创建可点击的按钮 | phrasing | type, value, disabled |
| select | 创建用于单选的下拉菜单或用于多选的滚动菜单 | option | multiple, size, disabled |
| option | 提供其父 select 元素的一个选项 | text | label, value, disabled, selected |
| optgroup | 将带有共同标签的 option 元素分组 | option | |
| textarea | 提供多行文本输入字段 | text | rows, cols, required, disabled, readonly |
| datalist* | 为其他输入元素设置默认值 | option | |

| 元素 | 描述 | 内容模型 | 属性 |
|---|---|---|---|
| keygen* | 标记 RSA 加密密钥对 | empty | keytype, challenge, disabled |
| output* | 标记表单中计算的输出 | phrasing | for, form, name |
| progress* | 创建显示任务或进程进度的小部件 | phrasing | value, max, form |
| meter* | 创建显示已知范围内值的小部件 | phrasing | value, min, max, low, high, optimum |

## 遗留元素

| 元素 | 描述 | 内容模型 | 属性 |
|---|---|---|---|
| big | 指示应呈现得比正常文本更大的文本 | phrasing | |
| font | 提供排版样式 | flow | face, size, color |
| blink | 动画化内容，使其出现和消失 | phrasing | |
| center | 使包含元素中的内容居中 | flow | |
| frameset | 将一组窗口框架分组，每个框架包含单独的文档 | frame | |
| frame | 定义属于浏览器 frameset 的文档窗口 | empty | src, rows, cols |
| noframes | 为不识别 frameset 的用户代理提供替代文档定义 | body content |

## 遗留元素（续）

| 元素 | 描述 | 内容模型 | 属性 |
|---|---|---|---|
| applet | 为 Java 小程序的执行提供容器 | flow | code, codebase, width, height |
| dir | 标记目录列表 | li | |
| strike | 标记已删除的文本 | text, phrasing | |

## 附录 B：CSS 属性

本附录中的表格汇总了可用于设置 HTML 元素样式的 CSS 属性。对于每个 CSS 属性，显示了可以分配给它的可能值、适用元素的默认或初始值，以及该属性的值是否由子元素继承。表格被分开以指示互补属性的组。

默认值为“ua-dependent”表示该值取决于用户代理或浏览器。

属性名称旁的星号 (*) 表示它是一个新的 CSS3 属性，可能不被所有浏览器支持。

## 值说明

| 值类型 | 描述 |
| :--- | :--- |
| <angle> | 介于 0 和 360 之间的正数或负数，后面紧跟 deg 或 rad |
| <color> | 颜色名称、#xxx、#xxxxxx 或 rgb(r, n, n)，其中 x 是十六进制数字（0 到 9、a、b、c、d、e、f），n 是 0 到 255 之间的整数或百分比 |
| <integer> | 没有小数部分的数字，包括 0，可能为负数 |

## 值说明（续）

| 值类型 | 描述 |
| --- | --- |
| <length> | 百分比或后跟 px、em、en、pt、in、mm、cm 之一的数字 |
| <name> | 表示已知对象的字母数字字符串 |
| <number> | 实数，可能为负数，带或不带小数部分 |
| <percentage> | 介于 0 和 100 之间的数字，后面紧跟百分号（%） |
| <position> | 表示 x 坐标和 y 坐标的一对数字 |
| <rational> | 介于 0 和 1 之间的数字 |
| <rectangle> | 表示矩形左上角和右下角的一对位置 |
| <string> | 字符字符串，可能为空 |
| <time> | 后面紧跟 s（秒）或 ms（毫秒）的数字 |
| <url> | url 后跟表示有效 URL 的字符串，括号内，例如 url(string) |

## CSS 属性

| 属性 | 值 | 默认值 | 是否继承 |
| --- | --- | --- | --- |
| alignment-adjust | auto \| baseline \| before-edge \| text-before-edge \| middle \| central \| after-edge \| text-after-edge \| ideographic \| alphabetic \| hanging \| mathematical \| <percentage> \| <length> | auto | no |

| 属性 | 值 | 默认值 | 是否继承 |
|---|---|---|---|
| alignment-baseline | baseline \| use-script \| before-edge \| text-before-edge \| after-edge \| text-after-edge \| central \| middle \| ideographic \| alphabetic \| hanging \| mathematical | baseline | no |

| 属性 | 值 | 默认值 | 是否继承 |
|---|---|---|---|
| animation | animation 简写表示法 | | no |
| animation-delay | <time> | 0 | no |
| animation-direction | normal \| alternate | normal | no |
| animation-duration | <time> | 0 | no |
| animation-iteration-count | infinite \| <integer> | 1 | no |
| animation-name | none \| IDENT | none | no |
| animation-play-state | running \| paused | running | no |
| animation-timing-function | ease \| linear \| ease-in \| ease-out \| ease-in-out \| cubic-bezier | ease | no |

| 属性 | 值 | 默认值 | 是否继承 |
|---|---|---|---|
| appearance | normal \| <element-name> \| inherit | normal | no |

| 属性 | 值 | 默认值 | 是否继承 |
|---|---|---|---|
| background | background 简写表示法 | | no |

## CSS 属性（续）

| 属性 | 值 | 默认值 | 是否继承 |
| :--- | :--- | :--- | :--- |
| background-attachment | scroll \| fixed \| local | scroll | no |
| background-break | bounding-box \| each-box \| continuous | continuous | no |
| background-clip | border-box \| padding-box | border-box | no |
| background-color | <color> | transparent | no |
| background-image | <url> \| none | none | no |
| background-origin | border-box \| padding-box \| content-box | padding-box | no |
| background-position | <percentage> \| <length> \| left \| center \| right \| top \| bottom | 0% 0% | no |
| background-repeat | repeat \| repeat-x \| repeat-y \| no-repeat \| space \| round | repeat | no |
| background-size | <length> \| <percentage> \| auto | auto | no |
| baseline-shift | baseline \| sub \| super \| <length> \| <percentage> | baseline | no |
| binding | none \| <url> | none | no |
| bookmark-label | content \| <name> \| <string> | content | no |
| bookmark-level | none \| <integer> | none | no |
| bookmark-target | self \| <url> \| <name> | self | no |

| 属性 | 值 | 默认值 | 是否继承 |
| :--- | :--- | :--- | :--- |
| border | border 简写表示法 | | no |
| border-bottom | border-bottom 简写表示法 | | no |
| border-bottom-color | <color> | current color | no |
| border-bottom-left-radius | <length> \| <percentage> | 0 | no |
| border-bottom-right-radius | <length> \| <percentage> | 0 | no |
| border-bottom-style | none \| hidden \| dotted \| dashed \| solid \| double \| groove \| ridge \| inset \| outset | none | no |
| border-bottom-width | <length> \| thin \| medium \| thick | medium | no |
| border-collapse | collapse \| separate \| inherit | separate | no |
| border-color | border-color 简写表示法 | | no |
| border-image | <url> \| none | none | no |
| border-left | border-left 简写表示法 | | no |
| border-left-color | <color> | current color | no |
| border-left-style | none \| hidden \| dotted \| dashed \| solid \| double \| groove \| ridge \| inset \| outset | none | no |
| border-left-width | <length> \| thin \| medium \| thick | medium | no |
| border-length | <length> \| <percentage> | auto | no |
| border-radius | <length> \| <percentage> | 0 | no |

