

![](img/e25e4472c1fc278a7ec6b680e8bc627d_357_0.png)

## EU Cookie 指令

欧盟 Cookie 指令是一项立法，要求位于欧盟国家的网站在设置任何 Cookie 之前先征得许可。然而，未来这一要求可能会成为全球浏览器设置的一部分，而不是由每个单独的网站承担征得设置 Cookie 许可的责任。

## 创建 Cookie

要创建 Cookie，请使用 document.cookie 属性将其分配给 JavaScript 的“Cookie 存储”，如下所示：

```
document.cookie = 'name=Superman';
<< "name=Superman"
```

document.cookie 属性表现为一种特殊的字符串。向其分配另一个 Cookie 不会覆盖整个属性，而只是将其追加到字符串末尾。因此，我们可以通过将更多 Cookie 分配给 document.cookie 来添加它们：

```
document.cookie = 'hero=true';
<< "hero=true"
document.cookie = 'city=Metropolis';
<< "city=Metropolis"
```

## 更改 Cookie 值

Cookie 的值可以通过使用相同的名称但不同的值重新分配给 document.cookie 来更改。以下代码将更新上一节中设置的两个 Cookie 的值：

```
document.cookie = 'name=Batman'
<< "name=Batman"
document.cookie = 'city=Gotham'
<< "city=Gotham"
```

## 读取 Cookie

要查看 Cookie 存储的当前内容，只需输入 `document.cookie`：

```
document.cookie:
<< "name=Batman; hero=true; city=Gotham"
```

我们可以使用 split 方法将字符串拆分为包含每个名称/值对的数组，然后使用 `for of` 循环遍历该数组：

```
const cookies = document.cookie.split('; ');
for (crumb of cookies){
  const [key, value] = crumb.split('=');
  console.log(`The value of ${key} is ${value}`);
}
<< The value of name is Batman
The value of hero is true
The value of city is Gotham
```

要查看 Cookie 在实际网站中的使用示例，可以访问几乎任何网站，打开浏览器控制台，然后输入 `document.cookie`。

## Cookie 过期日期

Cookie 默认是会话 Cookie。这意味着它们会在浏览器会话结束后被删除（当用户关闭浏览器标签页或窗口时）。可以通过在设置 Cookie 时在末尾添加 "; expires=date" 来使 Cookie 持久化——即超出浏览器会话仍然有效，其中 date 是 UTC 字符串格式 Day, DD-Mon-YYYY HH:MM:SS GMT 的日期值。以下示例设置了一个在一天后过期的 Cookie：

```
const expiryDate = new Date();
const tomorrow = expiryDate.getTime() + 1000 * 60 * 60 * 24;
expiryDate.setTime(tomorrow);

document.cookie = 'name=Batman; expires=${
  expiryDate.toUTCString()}';
```

另一种方法是设置 max-age 值。它以秒为单位取值，但在 Internet Explorer 10 之前的版本中不受支持：

```
document.cookie = 'name=Batman; max-age=86400' // 86400 secs
// = 1 day
```

> **不要依赖 Cookie 过期**
>
> 包含敏感信息的应用程序不应依赖使用这些方法使 Cookie 过期。在崩溃后使用“会话恢复”功能时，浏览器有时会保留本应已过期的 Cookie 中存储的信息。

## Cookie 的路径和域

默认情况下，Cookie 只能由设置该文件的同一目录和域中的页面读取。这是出于安全考虑，以限制对 Cookie 的访问。

可以更改路径，以便根目录中的任何页面都可以读取 Cookie。设置 Cookie 时，只需在末尾添加字符串 '; path=/' 即可：

```
document.cookie = 'name=Batman; path=/'
```

也可以通过在 Cookie 末尾添加 "; domain=domainName" 来设置域：

```
document.cookie = 'name=Batman; domain=sitepoint.com';
```

无论如何，Cookie 只能由创建它的域读取，但这样做将允许 sitepoint.com 的所有子域（例如 javascript.sitepoint.com 和 books.sitepoint.com）读取它。

## 安全 Cookie

在 Cookie 末尾添加字符串 '; secure' 可确保其仅通过安全的 HTTPS 网络传输：

```
document.cookie = 'name=Batman; secure';
```

## 删除 Cookie

要删除 Cookie，需要将其过期时间设置为过去的时间：

```
document.cookie = 'name=Batman; expires=Thu, 01 Jan 1970 00:00:01 GMT';
```

如果 Cookie 是会话 Cookie，则在关闭标签页或窗口时它会过期。

## 笨拙的 Cookie

JavaScript 的 Cookie 处理非常基础，而且也相当麻烦。许多开发者使用 Cookies.js² 或 jsCookie³ 等库。你甚至可以尝试开发自己的一组函数，以使处理 Cookie 更加容易。

- 2. https://github.com/ScottHamper/Cookies
- 3. https://github.com/js-cookie/js-cookie

## setTimeout()

window 对象提供了一些有用的方法来安排函数的执行，以及以固定间隔重复执行函数。

window.setTimeout() 方法将函数回调作为其第一个参数，将毫秒数作为其第二个参数。尝试在控制台中输入以下示例。它应该在三秒后（即 3000 毫秒）显示一个警告对话框：

```
window.setTimeout(() => alert("Time's Up!"), 3000);
<< 4
```

请注意，该方法返回一个整数。这是用于引用特定超时的 ID。还可以使用 window.clearTimeout() 方法取消超时。尝试再次调用代码，并记下返回的数字：

```
window.setTimeout(() => alert("Time's Up!"), 3000);
<< 5
```

现在在警告弹出之前快速输入以下代码，确保输入先前返回的数字（在你的情况中可能不是 5！）：

```
window.clearTimeout(5);
<< undefined
```

如果你足够快并且使用了正确的 ID，则警告被阻止发生。

## setInterval()

window.setInterval() 方法的工作方式与 window.setTimeout() 类似，区别在于它会在每给定的毫秒数后重复调用回调函数。

前一个示例使用了匿名函数，但也可以像这样使用命名函数：

```
function chant(){ console.log('Beetlejuice'); }
```

现在我们可以设置间隔并将其分配给一个变量：

```
const summon = window.setInterval(chant,1000);
<< 6
```

这应该每秒（1,000 毫秒）在控制台中显示消息“Beetlejuice”。

要停止此操作，可以使用 window.clearInterval() 方法并将变量 repeat 作为参数（这是因为 window.setInterval() 方法返回其 ID，因此它将被分配给变量 repeat）：

```
window.clearInterval(summon);
```

## 使用 this 关键字

在使用这些定时方法中的任何一个时，如果方法使用了 this 关键字，请小心。this 的绑定被设置为 window 对象，而不是方法所属的对象，因此可能会产生一些意外结果：

```
const person = {
name: 'Superman',
introduce() {
console.log(`Hi, I'm ${this.name}`);
}
};

setTimeout(person.introduce, 50);
<< Hi, I'm
```

在上面的示例中，this.name 的值为 undefined，因为代码正在查找名为 name 的 window 对象属性，而该属性不存在。

有办法将 this 绑定到对象上，这些内容将在第 12 章中讨论。

## 动画

setTimeout() 和 setInterval() 方法可用于为网页上的元素制作动画。例如，让我们创建一个显示彩色正方形并使其旋转的网页。创建一个名为“animation”的文件夹，其中包含名为 index.html、styles.css 和 main.js 的文件。将以下代码放入 index.html 中：

```
<!doctype html>
<html lang='en'>
<head>
<meta charset='utf-8'>
<title>Animation Example</title>
<link rel='stylesheet' href='styles.css'>
</head>
<body>
<div id='square'></div>
```

