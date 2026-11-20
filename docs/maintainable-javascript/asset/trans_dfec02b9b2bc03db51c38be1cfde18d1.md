

```
function getPerson() {
    if (condition) {
        return new Person("Nicholas");
    } else {
        return null;
    }
}
```

```
// Good
var person = getPerson();
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing against uninitialized variable
var person;
if (person !== null) {
    doSomething();
}
```

```
// Bad: Testing to see if an argument was passed
function doSomething(arg1, arg2, arg3, arg4) {
    if (arg1 !== null) {
        doSomethingElse();
    }
}
```

永远不要使用特殊值 undefined。要查看变量是否已定义，请使用 typeof 运算符：

```
// Good
if (typeof variable == "undefined") {
    // do something
}
```

```
// Bad: Using undefined literal
if (variable == undefined) {
    // do something
}
```

## 运算符间距

具有两个操作数的运算符前后必须各有一个空格，以使表达式清晰。运算符包括赋值运算符和逻辑运算符。

```
// Good
var found = (values[i] == item);
```

```
// Good
if (found && (count > 10)) {
    doSomething();
}
```

```
// Good
for (i = 0; i < count; i++) {
    process(i);
}
// Bad: Missing spaces
var found = (values[i]===item);
// Bad: Missing spaces
if (found&&(count>10)) {
    doSomething();
}
// Bad: Missing spaces
for (i=0; i<count; i++) {
    process(i);
}
```

## 括号间距

使用括号时，左括号后或右括号前不应有空格。

```
// Good
var found = (values[i] === item);

// Good
if (found && (count > 10)) {
    doSomething();
}

// Good
for (i = 0; i < count; i++) {
    process(i);
}

// Bad: Extra space after opening paren
var found = ( values[i] === item);

// Bad: Extra space before closing paren
if (found && (count > 10) ) {
    doSomething();
}

// Bad: Extra space around argument
for (i = 0; i < count; i++) {
    process( i );
}
```

## 对象字面量

对象字面量应采用以下格式：

- 左大括号应与包含语句位于同一行。
- 每个属性-值对应缩进一级，第一个属性应出现在左大括号之后的下一行。
- 每个属性-值对应应有未加引号的属性名，后跟冒号（冒号前无空格），后跟值。
- 如果值是函数，它应在属性名下换行，并且函数前后应各有一个空行。
- 可以插入其他空行以对相关属性进行分组或以其他方式提高可读性。
- 右大括号应单独占一行。

## 示例：

```
// Good
var object = {
    key1: value1,
    key2: value2,
    func: function() {
        // do something
    },
    key3: value3
};
```

```
// Bad: Improper indentation
var object = {
    key1: value1,
    key2: value2
};
```

```
// Bad: Missing blank lines around function
var object = {
    key1: value1,
    key2: value2,
    func: function() {
        // do something
    },
    key3: value3
};
```

当对象字面量作为参数传递给函数时，左大括号应与值为变量时的情况相同（位于同一行）。之前列出的所有其他格式规则仍然适用。

```
// Good
doSomething({
    key1: value1,
    key2: value2
});
// Bad: All on one line
doSomething({ key1: value1, key2: value2 });
```

## 注释

应频繁使用注释来帮助他人理解代码。在以下情况使用注释：

- 代码难以理解。
- 代码可能被误认为是错误。
- 必需但不明显的浏览器特定代码。
- 对象、方法或属性需要生成文档（使用适当的文档注释）。

## 单行注释

单行注释应用于记录一行代码或一组相关代码行。单行注释可用于三种方式：

- 单独一行，描述其下方的代码
- 行末，描述其前面的代码
- 多行，用于注释掉代码段

当位于单独一行时，单行注释应与其描述的代码处于相同的缩进级别，并应前面有一个空行。切勿在连续行上使用多个单行注释；应改用多行注释。

```
// Good
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: No empty line preceding comment
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: Wrong indentation
if (condition){
    // if you made it here, then all security checks passed
    allowed();
}
```

```
// Bad: this should be a multiline comment
// What you want to do is determine if the condition is true
// and only then allow the user in. The condition is calculated
// using several different functions and may change during the
// lifetime of the session.
if (condition) {
    // if you made it here, then all security checks passed
    allowed();
}
```

对于行末的单行注释，确保代码结束与注释开始之间至少有一个缩进级别：

```
// Good
var result = something + somethingElse; // somethingElse will never be null

// Bad: Not enough space between code and comment
var result = something + somethingElse;// somethingElse will never be null
```

只有在连续行上注释掉大段代码时，才允许有多个单行注释。多行注释不应为此目的使用：

```
// Good
// if (condition){
//     doSomething();
//     thenDoSomethingElse();
// }
```

## 多行注释

多行注释应用于记录需要更多解释的代码。每个多行注释应至少有三行：

- 第一行仅包含 `/*` 注释开始符。此行不允许有其他文本。
- 下一行或多行有一个与第一行中的 `*` 对齐的 `*`。这些行允许有文本。
- 最后一行有与前面行对齐的 `*/` 注释结束符。此行不允许有其他文本。

多行注释的第一行应与其描述的代码处于相同的缩进级别。每个后续行应有相同的缩进加一个空格（以正确对齐 `*` 字符）。每个多行注释前应有一个空行。

```
// Good
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: No empty line preceding comment
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: Missing a space after asterisk
if (condition){
/*
 *if you made it here,
 *then all security checks passed
 * allowed*/;
}
```

```
// Bad: Wrong indentation
if (condition){
/*
 * if you made it here,
 * then all security checks passed
 * allowed*/;
}
```

```
// Bad: Don't use multi-line comments for trailing comments
var result = something + somethingElse; /*somethingElse will never be null*/
```

## 注释标注

注释可用于用其他信息标注代码片段。这些标注采用单个单词后跟冒号的形式。可接受的标注有：

- TODO
  表示代码尚未完成。应包含有关下一步骤的信息。

## HACK

表示代码正在使用捷径。应包含使用该捷径的原因信息。这也可能表明最好想出更好的方法来解决问题。

## XXX

表示代码有问题，应尽快修复。

## FIXME

表示代码有问题，应尽快修复。比 XXX 重要性低。

## REVIEW

表示代码需要审查以进行潜在更改。

这些标注可与单行注释或多行注释一起使用，并应遵循与常规注释类型相同的格式规则。

## 示例：

```
// Good
// TODO: I'd like to find a way to make this faster
doSomething();
```

```
// Good
/*
 * HACK: Have to do this for IE. I plan on revisiting in
 * the future when I have more time. This probably should
 * get replaced before v1.2.
 */
if (document.all) {
    doSomething();
}
```

```
// Good
// REVIEW: Is there a better way to do this?
if (document.all) {
    doSomething();
}
```

```
// Bad: Annotation spacing is incorrect
// TODO : I'd like to find a way to make this faster
doSomething();
```

```
// Bad: Comment should be at the same indentation as code
// REVIEW: Is there a better way to do this?
if (document.all) {
    doSomething();
}
```

