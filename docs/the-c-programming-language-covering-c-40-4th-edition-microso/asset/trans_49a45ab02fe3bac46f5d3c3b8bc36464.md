

```xml
<members>
<member name="T:Graphics.Point">
<summary>
Class <c>Point</c> models a point in a two-dimensional
plane.
</summary>
<member name="F:Graphics.Point.x">
<summary>
Instance variable <c>x</c> represents the point's
x-coordinate.
</summary>
<member name="F:Graphics.Point.y">
<summary>
Instance variable <c>y</c> represents the point's
y-coordinate.
</summary>
<member name="M:Graphics.Point.#ctor">
<summary>
This constructor initializes the new point to
(0,0).
</summary>
<member name="M:Graphics.Point.#ctor(System.Int32,System.Int32)">
<summary>
This constructor initializes the new point to
(<paramref name="x"/>,<paramref name="y"/>).
</summary>
<param>
<c>x</c> is the new point's x-coordinate.
</param>
<param>
<c>y</c> is the new point's y-coordinate.
</param>
<member name="M:Graphics.Point.Move(System.Int32,System.Int32)">
<summary>
This method changes the point's location to
the given coordinates.
</summary>
<param>
<c>x</c> is the new x-coordinate.
</param>
<param>
<c>y</c> is the new y-coordinate.
</param>
<see cref="M:Graphics.Point.Translate(System.Int32,System.Int32)"/>
</member>
<member name="M:Graphics.Point.Translate(System.Int32,System.Int32)">
<summary>
This method changes the point's location by
the given x- and y-offsets.
</summary>
<example>
For example:
<code>
Point p = new Point(3,5);
p.Translate(-1,3);
</code>
<c>p</c> now has the value (2,8).
</example>
<param>
<paramref name="x"/> is the relative x-offset.
</param>
<param>
<paramref name="y"/> is the relative y-offset.
</param>
<see cref="M:Graphics.Point.Move(System.Int32,System.Int32)"/>
</member>
<member name="M:Graphics.Point.Equals(System.Object)">
<summary>
This method determines whether two points have the same
location.
</summary>
<param>
<paramref name="obj"/> is the object to be compared to the current
object.
</param>
<returns>
True if the points have the same location and they have
the exact same type; otherwise, false.
</returns>
<see cref="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)"/>
<seealso cref="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.ToString">
<summary>Reports a point's location as a string.</summary>
<returns>
A string representing a point's location, in the form
{X=<i>x</i>, Y=<i>y</i>}, without any leading, trailing, or embedded
whitespace.
</returns>
</member>
<member name="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)">
<summary>
This operator determines whether two points have the
same
location.
</summary>
<param>
<c>p1</c> is the first point to be compared.
</param>
<param>
<c>p2</c> is the second point to be compared.
</param>
<returns>
True if the points have the same location and they have
the exact same type; otherwise, false.
</returns>
<seealso cref="M:Graphics.Point.Equals(System.Object)"/>
<seealso cref="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.op_Inequality(Graphics.Point,Graphics.Point)">
<summary>
This operator determines whether two points have the
same
location.
</summary>
<param>
<c>p1</c> is the first point to be compared.
</param>
<param>
<c>p2</c> is the second point to be compared.
</param>
<returns>
True if the points do not have the same location and
the
exact same type; otherwise, false.
</returns>
<seealso cref="M:Graphics.Point.Equals(System.Object)"/>
<seealso cref="M:Graphics.Point.op_Equality(Graphics.Point,Graphics.Point)"/>
</member>
<member name="M:Graphics.Point.Main">
<summary>
This is the entry point of the Point class testing
param.
This program tests each method and operator, and
is intended to be run after any nontrivial maintenance has
been performed on the Point class.
</summary>
</member>
<member name="P:Graphics.Point.X">
<value>
Property <c>X</c> represents the point's
x-coordinate.
</value>
</member>
<member name="P:Graphics.Point.Y">
<value>
Property <c>Y</c> represents the point's
y-coordinate.
</value>
</member>
</members>
</doc>
```

本附录包含主文档中出现的词法和语法语法的摘要，以及不安全代码的语法扩展。语法产生式在此处的出现顺序与它们在主文档中出现的顺序相同。

## B.1 词法语法

```
input:
    input-section_opt

input-section:
    input-section-part
    input-section input-section-part

input-section-part:
    input-elements_opt new-line
    pp-directive

input-elements:
    input-element
    input-elements input-element

input-element:
    whitespace
    comment
    token
```

### B.1.1 行终止符

```
new-line:
    Carriage return character (U+000D)
    Line feed character (U+000A)
    Carriage return character (U+000D) followed by line feed character (U+000A)
    Next line character (U+0085)
    Line separator character (U+2028)
    Paragraph separator character (U+2029)
```

### B.1.2 注释

```
comment:
single-line-comment
delimited-comment
```

```
single-line-comment:// input-characters_opt
```

```
input-characters:
input-character
input-characters input-character
```

```
input-character:
Any Unicode character except a new-line-character
```

```
new-line-character:
Carriage return character (U+000D)
Line feed character (U+000A)
Next line character (U+0085)
Line separator character (U+2028)
Paragraph separator character (U+2029)
```

```
delimited-comment:
/* delimited-comment-text_opt asterisks */
```

```
delimited-comment-text:
delimited-comment-section
delimited-comment-text delimited-comment-section
```

```
delimited-comment-section:
/
asterisks_opt not-slash-or-asterisk
```

```
asterisks:
*
asterisks *
```

```
not-slash-or-asterisk:
Any Unicode character except / or *
```

### B.1.3 空白字符

whitespace:
任何具有 Unicode 类 Zs 的字符
水平制表符字符 (U+0009)
垂直制表符字符 (U+000B)
换页符字符 (U+000C)

### B.1.4 标记

token:
标识符
关键字
整数文本
实数文本
字符文本
字符串文本
运算符或标点符号

### B.1.5 Unicode 字符转义序列

```
unicode-escape-sequence:
\u hex-digit hex-digit hex-digit hex-digit
\U hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit hex-digit
```

### B.1.6 标识符

identifier:
available-identifier
@ identifier-or-keyword
available-identifier:
不是关键字的标识符或关键字
identifier-or-keyword:
identifier-start-character identifier-part-characters_opt
identifier-start-character:
letter-character
_ (下划线字符 U+005F)
identifier-part-characters:
identifier-part-character
identifier-part-characters identifier-part-character

identifier-part-character:
  letter-character
  decimal-digit-character
  connecting-character
  combining-character
  formatting-character

letter-character:
  类为 Lu、Ll、Lt、Lm、Lo 或 Nl 的 Unicode 字符
  表示类为 Lu、Ll、Lt、Lm、Lo 或 Nl 的字符的 Unicode 转义序列

combining-character:
  类为 Mn 或 Mc 的 Unicode 字符
  表示类为 Mn 或 Mc 的字符的 Unicode 转义序列

decimal-digit-character:
  类为 Nd 的 Unicode 字符
  表示类为 Nd 的字符的 Unicode 转义序列

connecting-character:
  类为 Pc 的 Unicode 字符
  表示类为 Pc 的字符的 Unicode 转义序列

formatting-character:
  类为 Cf 的 Unicode 字符
  表示类为 Cf 的字符的 Unicode 转义序列

### B.1.7 关键字

- 关键字：以下之一
- abstract as base bool break
- class case catch char checked
- delegate const continue decimal default
- do double decimal else enum
- event explicit extern false finally
- fixed float for false goto
- if implicit in for foreach interface
- internal is lock int long namespace
- new null object operator out
- override params private protected public
- readonly return return protected sealed
- short sizeof stackalloc static string
- struct switch this throw true
- try typeof uint ulong unchecked
- unsafe ushort using virtual void
- volatile while

