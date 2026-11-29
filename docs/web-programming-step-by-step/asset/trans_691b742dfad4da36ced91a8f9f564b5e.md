

## CSS3 属性参考（部分）

| CSS 属性 | 描述 | 值 |
| :--- | :--- | :--- |
| background | 所有背景值 | 颜色, URL, 位置, 大小, ... |
| background-color | 元素的背景颜色 | 颜色（名称、RGB 或十六进制） |
| background-image | 背景中的图像 | url（图像 URL） |
| background-position | 背景图像的位置 | x/y 为 top, bottom, left, right, center, 或大小（px, pt, %, em） |
| background-size | 背景图像的缩放 | 大小（px, pt, %, em）, cover, contain |
| background-repeat | 图像是否应重复 | repeat（默认）, repeat-x, repeat-y, 或 no-repeat |
| background-attachment | 图像是否滚动 | scroll（默认）, fixed |
| border | 所有边框的所有属性 | ... |
| border-color, border-width, border-style | 所有四个边框的属性 | ... |
| border-bottom, border-left, border-right, border-top | 单个边框的所有属性 | ... |
| border-bottom-color, border-left-style, ... | 特定边侧的特定边框属性 | ... |
| border-collapse | 设置表格边框是合并为单个边框还是分离（默认） | separate（默认）或 collapse |
| border-radius | 圆角边框 | 大小（px, pt, em） |
| box-shadow | 元素下方的投影阴影 | 阴影水平和垂直偏移的两个大小（px, pt, em, %），第三个大小为模糊大小，后跟可选颜色和可选 inset 用于内部阴影 |
| caption-side | 表格标题的位置 | top（默认）, bottom, left, right |
| color | 前景（文本）颜色 | 颜色（名称、RGB 或十六进制） |
| column-count | 要使用的列数 | 整数 |
| column-fill | 如何选择列大小 | balance（默认）, auto |
| column-gap | 列之间的间距 | 大小（px, pt, %, em） |
| column-rule | 列之间的垂直线 | 宽度, 样式, 颜色（类似边框） |
| column-span | 元素跨越多列 | 1（默认）或 all |
| column-width | 每列的宽度 | 大小（px, pt, %, em） |
| clear | 将此元素移至先前浮动元素下方 | left, right, both, none（默认） |
| cursor | 要使用的鼠标光标 | auto（默认）, crosshair, move, pointer, progress, wait, ... |
| display | 元素的布局方式 | block, inline, none, ... |
| @font-face | 在页面中嵌入字体 | @font-face { font-family: "name"; src: url(URL); format("format"); } |
| font | 设置所有字体属性 | 样式 粗细 大小 字体系列 |
| font-family | 要使用的字体名称 | 例如 "Courier New" 这样的名称 |
| font-size | 要显示的文本大小 | 单位值, 百分比, 命名值 |
| font-style | 是否斜体 | normal（默认）, italic, oblique |
| font-weight | 是否加粗 | normal（默认）, bold, bolder, ... |
| font-variant | 将小写显示为大写 | normal（默认）, small-caps |
| height | 元素内容的高度 | 大小（px, pt, %, em） |
| letter-spacing | 字母之间的水平间距 | 大小（px, pt, %, em） |
| line-height | 每行的垂直大小 | 大小（px, pt, %, em） |
| list-style | 设置所有列表样式属性 | 图像, 位置, 类型, ... |
| list-style-image | 列表项项目符号的图像 | url(url) |
| list-style-position | 列表项项目符号的位置 | outside（默认）, inside |
| list-style-type | 列表中项目符号或编号的样式 | none, disc, circle, decimal, lower-roman, upper-roman, lower-alpha, upper-alpha, lower-greek, hebrew, armenian, ... |
| margin | 四边的外边距 | 大小（px, pt, %, em） |
| margin-bottom, margin-left, margin-right, margin-top | 特定边的外边距 | 大小（px, pt, %, em） |
| max-width, max-height, min-width, min-height | 元素的最小/最大大小 | 大小（px, pt, %, em） |
| opacity | 元素透明度 | 0.0（透明）到 1.0 之间的实数 |
| overflow | 如果元素内容大于元素时的操作 | visible（默认）, hidden, scroll, auto |
| padding | 四边的内边距 | 大小（px, pt, %, em） |
| padding-bottom, padding-left, padding-right, padding-top | 特定边的内边距 | 大小（px, pt, %, em） |
| position | 元素在页面上的位置 | relative, absolute, fixed |
| text-align | 文本水平对齐 | left, center, right, justify |
| text-decoration | 下划线等 | underline, overline, line-through, blink, none |
| text-indent | 首行缩进 | 大小（px, pt, %, em） |
| text-overflow | 如何处理过长文本 | clip, ellipsis, ellipsis-word |
| text-shadow | 文本旁的“投影阴影” | 两个距离（px, pt, %, em）加上可选阴影颜色 |
| text-transform | 修改文本大小写 | capitalize, uppercase, lowercase |
| text-wrap | 文本行如何换行 | normal（默认）, none, unrestricted, suppress |
| top, bottom, left, right | 元素边缘的偏移量 | px, pt, em 或 % 的大小 |
| vertical-align | 内联元素的垂直对齐 | baseline（默认）, top, middle, bottom, sub, super, text-top, text-bottom, 或大小值或 % |
| visibility | 内容是否可见 | visible（默认）或 hidden |
| white-space | 浏览器如何显示空格 | normal（默认）, nowrap, pre, pre-line, pre-wrap |
| word-spacing | 单词之间的水平间距 | 大小（px, pt, %, em） |
| width | 元素内容的宽度 | 大小（px, pt, %, em） |
| z-index | 三维排序 | auto（默认）或整数 |

## PHP

### 类型

| 类型 | 描述 | 示例 |
| :--- | :--- | :--- |
| int | 整数 | 42, -17 |
| float 即 double | 实数 | 3.14, 2.4e-6 |
| boolean 即 bool | 逻辑值 | TRUE, FALSE |
| string | 文本字符串 | "Hello there", 'how are you' |
| array | 基于 0 的元素索引列表 | |
| object | 状态和行为的封装 | |
| NULL | 对象的缺失 | |

### 数学

| 属性/函数 | 描述 |
| :--- | :--- |
| M_PI | π, 3.14159265..., 圆周长与直径之比 |
| M_E | e, 2.7182818..., 自然对数的底数 |
| M_LN2 | log<sub>e</sub> 2, 或 0.693147... |
| abs(n) | 绝对值 |
| ceil(n), floor(n) | 向上取整（进位）和向下取整（舍位） |
| cos(a), sin(a), tan(a) | 给定角度（弧度）的余弦、正弦、正切 |
| log(n), log10(n) | 自然对数（或任意底数的对数）和以 10 为底的对数 |
| min, max(a, b, ...) | 一组值中的最小值或最大值 |
| pow(base, exp) | 幂运算 |
| rand() rand(min, max) | 给定范围内的随机整数，包含两端 |
| round(n) round(n, digits) | 将数字四舍五入到最接近的整数或小数位 |
| sqrt(n) | 平方根 |

### 字符串

| 函数 | 描述 |
| --- | --- |
| strlen(s) | 返回字符串的长度 |
| strtoupper(s), strtolower(s) | 将字符串大写或小写 |
| trim(s), ltrim(s), rtrim(s) | 删除字符串边缘的空白 |
| strstr(haystack, needle), strrchr(h, n) | 搜索字符串（haystack）以查看其是否从开头（strstr）或结尾（strrchr）包含另一个字符串（needle） |
| substr(s, start), substr(s, start, length) | 由起始索引和长度指定的字符串子部分 |
| str_replace(s, from, to) | 将一个子字符串的所有出现替换为另一个 |
| explode(delim, s), implode(delim, a), str_split(s) | 将字符串拆分为数组并将其重新组合 |
| strcmp(s1, s2), strcasecmp(s1, s2) | 比较两个字符串 |
| str_shuffle(s) | 随机重新排列字符串中的字母 |
| strrev(s) | 反转字符串 |
| htmlspecialchars(s) | 将字符转换为 HTML 实体引用以确保安全 |
| ord(c), chr(n) | 在 ASCII 值和字符之间转换 |
| str_pad(s, length) | 将字符串填充到特定长度 |
| str_repeat(s, times) | 从另一个字符串的重复生成字符串 |
| printf(format, ...) | 使用 C 风格 printf 语法打印格式化字符串 |
| sprintf(format, ...), sscanf(f, format, ...) | 返回格式化字符串或从字符串读取数据 |
| similar_text(s1, s2) | 返回两个字符串之间的共同字符数 |
| levenshtein(s1, s2) | 返回两个字符串之间的编辑距离（要从一个字符串转换为另一个字符串，必须添加/删除/更改多少个字符） |

