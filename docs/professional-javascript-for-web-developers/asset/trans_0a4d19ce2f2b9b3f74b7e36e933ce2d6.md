

请注意，在 iOS 3 之前，操作系统的版本号不会出现在用户代理字符串中。

默认 Android 浏览器通常遵循 iOS 设定的格式，但没有移动版本（Mobile 标记仍然存在）。例如：

```
Mozilla/5.0 (Linux; U; Android 2.2; en-us; Nexus One Build/FRF91)
AppleWebKit/533.1 (KHTML, like Gecko) Version/4.0 Mobile Safari/533.1
```

此用户代理字符串来自 Google Nexus One 手机，但其他 Android 设备遵循相同的模式。

## 使用用户代理检测

使用用户代理字符串检测特定浏览器可能会相当复杂，因为现代浏览器中用户代理字符串的历史和用途。通常有必要先确定浏览器信息需要多具体。通常，了解渲染引擎和最低版本足以确定正确的行动方案。例如，不推荐以下做法：

```
if (isIE6 || isIE7) { //avoid!!! }
```

在此示例中，如果浏览器是 Internet Explorer 6 或 7 版本，则会执行代码。此代码非常脆弱，因为它依赖于特定的浏览器版本来确定要执行的操作。版本 8 应该如何处理？每当发布新版本的 Internet Explorer 时，都需要更新此代码。但是，使用如下示例所示的相对版本号可以避免此问题：

```
if (ieVer >= 6) { //code }
```

此重写示例检查 Internet Explorer 的版本是否至少为 6，以确定正确的行动方案。这样做可确保此代码在将来继续正常工作。浏览器检测脚本专注于这种用于识别浏览器的方法。

## 识别渲染引擎

如前所述，浏览器的确切名称和版本不如所使用的渲染引擎重要。如果 Firefox、Camino 和 Netscape 都使用相同版本的 Gecko，则它们的功能将相同。同样，任何使用 Safari 3 所用相同版本的 WebKit 的浏览器很可能具有相同的功能。因此，此脚本专注于检测五大渲染引擎：Internet Explorer、Gecko、WebKit、KHTML 和 Opera。

此脚本使用模块增强模式来封装检测脚本并避免添加不必要的全局变量。基本代码结构如下：

```
var client = function() {
    var engine = {
        //rendering engines
        ie: 0,
        gecko: 0,
        webkit: 0,
        khtml: 0,
        opera: 0,

        //specific version
        ver: null
    };

    //detection of rendering engines/platforms/devices here

    return {
        engine: engine
    };
}();
```

在此代码中，声明了一个名为 `client` 的全局变量来保存信息。在匿名函数中有一个名为 `engine` 的局部变量，它包含带有一些默认设置的对象字面量。每个渲染引擎由一个设置为 0 的属性表示。如果检测到特定引擎，则该引擎的版本将作为浮点值放入相应的属性中。渲染引擎的完整版本（字符串）放入 `ver` 属性中。此设置允许如下代码：

```
if (client.engine.ie) { //if it's IE, client.engine.ie is greater than 0
    //IE-specific code
} else if (client.engine.gecko > 1.5){
    if (client.engine.ver == "1.8.1"){
        //do something specific to this version
    }
}
```

每当检测到渲染引擎时，`client.engine` 上的其属性将设置为大于 0 的数字，该数字转换为布尔值 `true`。这允许在 `if` 语句中使用属性来确定正在使用的渲染引擎，即使不需要特定版本。由于每个属性都包含浮点值，因此可能会丢失一些版本信息。例如，字符串 `"1.8.1"` 在传递给 `parseFloat()` 时会变成数字 1.8。`ver` 属性确保在必要时可以使用完整版本。

要识别正确的渲染引擎，需要按正确顺序进行测试。测试顺序错误可能会因用户代理不一致而导致错误结果。出于此原因，第一步是识别 Opera，因为其用户代理字符串可能会完全模仿其他浏览器。Opera 的用户代理字符串不可信，因为它在所有情况下都不会将自身标识为 Opera。

要识别 Opera，需要查找 `window.opera` 对象。该对象存在于 Opera 5 及更高版本的所有版本中，用于识别浏览器信息并直接与浏览器交互。在 7.6 之后的版本中，名为 `version()` 的方法将浏览器版本号作为字符串返回，这是确定 Opera 版本号的最佳方法。早期版本可以使用用户代理字符串进行检测，因为不支持身份伪装。但是，由于 2010 年底 Opera 的最新版本为 10.63，不太可能有人使用 7.6 之前的版本。渲染引擎检测代码的第一步如下：

```
if (window.opera) {
    engine.ver = window.opera.version();
    engine.opera = parseFloat(engine.ver);
}
```

版本的字符串表示存储在 `engine.ver` 中，浮点表示存储在 `engine.opera` 中。如果浏览器是 Opera，则对 `window.opera` 的测试将返回 `true`。否则，是时候检测另一个浏览器了。

下一个要检测的逻辑渲染引擎是 WebKit。由于 WebKit 的用户代理字符串包含 "Gecko" 和 "KHTML"，如果先检查这些渲染引擎，可能会返回错误结果。

但是，WebKit 的用户代理字符串是唯一包含字符串 "AppleWebKit" 的字符串，因此它是最合理的检查对象。以下是如何执行此操作的示例：

```
var ua = navigator.userAgent;

if (window.opera) {
    engine.ver = window.opera.version();
    engine.opera = parseFloat(engine.ver);
} else if (/AppleWebKit\/(\S+)/.test(ua)) {
    engine.ver = RegExp["$1"];
    engine.webkit = parseFloat(engine.ver);
}
```

此代码首先将用户代理字符串存储在名为 `ua` 的变量中。正则表达式测试用户代理字符串中是否存在 `AppleWebKit`，并在版本号周围使用捕获组。由于实际版本号可能包含数字、小数点和字母的混合，因此使用非空白特殊字符 (`\S`)。版本号与用户代理字符串下一部分之间的分隔符是空格，因此此模式确保会捕获所有版本。`test()` 方法将正则表达式与用户代理字符串进行匹配。如果返回 `true`，则捕获的版本号将存储在 `engine.ver` 中，浮点表示将存储在 `engine.webkit` 中。WebKit 版本对应 Safari 版本，如下表所示。

| SAFARI 版本 | 最低 WEBKIT 版本 |
| :--- | :--- |
| 1.0 到 1.0.2 | 85.7 |
| 1.0.3 | 85.8.2 |
| 1.1 到 1.1.1 | 100 |
| 1.2.2 | 125.2 |
| 1.2.3 | 125.4 |
| 1.2.4 | 125.5.5 |
| 1.3 | 312.1 |
| 1.3.1 | 312.5 |
| 1.3.2 | 312.8 |
| 2.0 | 412 |
| 2.0.1 | 412.7 |
| 2.0.2 | 416.11 |
| 2.0.3 | 417.9 |
| 2.0.4 | 418.8 |
| 3.0.4 | 523.10 |
| 3.1 | 525 |

有时 Safari 版本与 WebKit 版本不完全匹配，可能会有小数点偏差。上表指示最可能的 WebKit 版本，但并不精确。

下一个要测试的渲染引擎是 KHTML。再次，此用户代理字符串包含 "Gecko"，因此在首先排除 KHTML 之前，无法准确检测基于 Gecko 的浏览器。KHTML 版本以类似于 WebKit 的格式包含在用户代理字符串中，因此使用类似的正则表达式。此外，由于 Konqueror 3.1 及更早版本不特定包含 KHTML 版本，因此改用 Konqueror 版本。以下是示例：

```
var ua = navigator.userAgent;
if (window.opera) {
    engine.ver = window.opera.version();
    engine.opera = parseFloat(engine.ver);
} else if (/AppleWebKit\/(\S+)/.test(ua)) {
    engine.ver = RegExp["$1"];
    engine.webkit = parseFloat(engine.ver);
}
```

