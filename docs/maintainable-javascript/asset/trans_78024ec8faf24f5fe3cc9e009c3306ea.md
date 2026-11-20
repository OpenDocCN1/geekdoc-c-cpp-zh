

## if 语句

if 类语句应采用以下形式：

```
if (condition) {
 statements
}

if (condition) {
 statements
} else {
 statements
}

if (condition) {
 statements
} else if (condition) {
 statements
} else {
 statements
}
```

if 语句的任何部分都不允许省略花括号。

```
// Good
if (condition) {
 doSomething();
}

// Bad: Improper spacing
if (condition){
 doSomething();
}

// Bad: Missing braces
if (condition)
 doSomething();

// Bad: All on one line
if (condition) { doSomething(); }

// Bad: All on one line without braces
if (condition) doSomething();
```

## for 语句

for 类语句应采用以下形式：

```
for (initialization; condition; update) {
 statements
}

for (variable in object) {
 statements
}
```

不应在 `for` 语句的初始化部分声明变量。

```
// Good
var i,
    len;

for (i=0, len=10; i < len; i++) {
  // code
}
```

```
// Bad: Variables declared during initialization
for (var i=0, len=10; i < len; i++) {
  // code
}
```

```
// Bad: Variables declared during initialization
for (var prop in object) {
  // code
}
```

使用 `for-in` 语句时，请仔细检查是否需要使用 `hasOwnProperty()` 来过滤对象成员。

## while 语句

`while` 类语句应采用以下形式：

```
while (condition) {
  statements
}
```

## do 语句

`do` 类语句应采用以下形式：

```
do {
  statements
} while (condition);
```

请注意，分号是该语句的最后部分。`while` 关键字前后应有空格。

## switch 语句

`switch` 类语句应采用以下形式：

```
switch (expression) {
  case expression:
    statements

  default:
    statements
}
```

每个 case 在 switch 下缩进一级。第一个 case 之后的每个 case（包括 default）前应有一个空行。

每组语句（default 除外）应以 break、return、throw 或表示 fall-through 的注释结尾。

```
// Good
switch (value) {
    case 1:
        /* falls through */
    case 2:
        doSomething();
        break;
    case 3:
        return true;
    default:
        throw new Error("This shouldn't happen.");
}
```

如果 switch 没有 default case，则应使用注释说明。

```
// Good
switch (value) {
    case 1:
        /* falls through */
    case 2:
        doSomething();
        break;
    case 3:
        return true;
}
// no default
```

## try 语句

try 类语句应采用以下形式：

```
try {
    statements
} catch (variable) {
    statements
}

try {
    statements
} catch (variable) {
    statements
} finally {
    statements
}
```

## 空白

空行通过分隔逻辑相关的代码部分来提高可读性。

以下情况应始终使用两个空行：

- 源文件的各个部分之间
- 类和接口定义之间

以下情况应始终使用一个空行：

- 方法之间
- 方法中的局部变量与其第一条语句之间
- 多行或单行注释之前
- 方法内部的逻辑部分之间，以提高可读性

以下情况应使用空格：

- 关键字后跟括号时，应用空格分隔。
- 参数列表中的逗号后应出现空格。
- 除点（.）外，所有二元运算符都应与其操作数用空格分隔。空格绝不应将一元运算符（如一元减号、递增（++）和递减（--））与其操作数分隔。
- for 语句中的表达式应用空格分隔。

### 应避免的事项

- 切勿使用基本包装类型（如 String）来创建新对象。
- 切勿使用 eval()。
- 切勿使用 with 语句。该语句在严格模式下不可用，且未来 ECMAScript 版本中可能也不会可用。

## 构建工具

虽然许多构建工具并非专门针对 JavaScript，但它们在管理大型 JavaScript 项目时仍然非常有用：

- **Ant**
  我用于 JavaScript 项目的首选构建工具。基于 Java 的构建系统。

- **Buildy**
  基于 Node.js 的构建系统，内置支持与 JavaScript 和 CSS 相关的任务。

- **Gmake**
  一款较老的构建工具，在 Unix 爱好者中仍然很受欢迎。jQuery 使用 Gmake。

- **Grunt**
  基于 Node.js 的构建系统，内置支持 JavaScript 相关任务，如缩小和连接。

- **Jammmit**
  基于 Ruby 的资源打包工具，处理缩小、验证等。

- **Jasy**
  基于 Python 的构建系统。

- **Rake**
  用 Ruby 编写的与 Gmake 类似的实用程序。使用 Sass（一种流行的 CSS 预处理器）的项目倾向于使用 Rake。

- **Sprockets**
  基于 Rack 的构建系统。

## 文档生成器

文档生成器从源代码中的注释创建文档：

### Docco

一种并排文档生成器，将文档与代码并排显示。使用 CoffeeScript 编写。

### Dojo 文档工具

Dojo 的官方文档生成器。使用 PHP 编写。

### JoDoc

一种使用 Markdown 语法的 JavaScript 文档生成器。使用 JavaScript 编写。

### JSToolKit

基于 Java 的文档生成器。最常用的文档生成器之一。

### Natural Docs

一种通用文档生成器，适用于多种语言。使用 Perl 编写。

### NDoc

PDoc 的 JavaScript 移植版。

### PDoc

Prototype 的官方文档生成器。使用 Ruby 编写。

### YUI Doc

YUI 文档生成器。使用 JavaScript 编写。

## 代码检查工具

代码检查工具可帮助识别代码中有问题的样式和模式：

### JSLint

Douglas Crockford 的代码质量工具。

### JSHint

JSLint 的一个分支，具有更多可配置选项。

## 缩小工具

缩小工具通过删除不必要的注释和空格（并可能执行其他代码优化）来使 JavaScript 文件更小。

### Closure Compiler

Google 的基于 Java 的 JavaScript 缩小工具。

### UglifyJS

基于 Node.js 的 JavaScript 缩小工具。

### YUI Compressor

基于 Java 的 JavaScript 和 CSS 缩小工具。

## 测试工具

测试工具允许你编写和执行测试，以验证代码的行为：

### Jasmine

一种行为驱动的 JavaScript 测试框架。

### JsTestDriver

Google 的单元测试框架，包括自动化浏览器测试。

### PhantomJS

一种专为测试设计的无头 WebKit 浏览器。默认可与 QUnit 和 Jasmine 一起使用，也可通过驱动程序系统与其他框架一起使用。

### QUnit

jQuery 单元测试框架。

### Selenium

一种可用于浏览器测试的功能测试框架。

### Yeti

一种用于浏览器中 JavaScript 测试的测试框架。

### YUI Test

YUI 单元测试框架。

- 符号
- != 运算符，45
- == 运算符，46, 84
- === 运算符，45
- !== 运算符，46, 84

- A
  - Adams, Douglas，125
  - addClass() 函数，98
  - addEventListener() 函数，58
  - addItem() 函数，62
  - AMD（异步模块定义）
    - 模块，75–76
  - Android 代码风格指南（面向贡献者），9
  - 匿名函数，43
  - Ant 构建工具
    - 简介，133
    - 烘焙文件，148–149
    - 构建时压缩，158
    - build.xml 文件，133–134
    - 构建项目，137
    - 连接，145
    - 创建构建目录，177
    - 安装，133
    - 属性，136
    - 运行构建，134
    - 目标依赖，135
  - Apache Web 服务器，158
  - 应用程序逻辑，80
  - <%= %> 任务
    - 简介，140
    - 可执行属性，156
    - fallbackerror 属性，142
  - 并行属性，141, 163
  - YUI Compressor 与之，153
  - 数组字面量
    - 简介，19
    - 方括号与之，19
  - Array 对象
    - forEach() 方法，106, 111
    - isArray() 方法，88
    - length 属性，108
  - Array 引用类型，85, 88
  - ASI（自动分号插入），7, 9
  - 异步模块定义（AMD）
    - 模块，75–76
  - 自动化测试
    - 简介，167
    - JsTestDriver 实用程序，173–175
    - PhantomJS 引擎，172–173
    - Yeti 工具，171
    - YUI Test Selenium Server，167–170
  - 自动分号插入（ASI），7, 9
  - 自动化
    - 优缺点，125
    - Ant 构建工具，133–137
    - 组装最终系统，177–184
    - 自动化测试，167–175
    - 烘焙文件，148–149
    - 代码验证，139–143
    - 压缩过程，157–160
    - 连接，145–147
    - 文档生成器，161–165
    - 文件和目录结构，127–132
    - 缩小过程，151–157
- B
  - 烘焙文件，148–149

