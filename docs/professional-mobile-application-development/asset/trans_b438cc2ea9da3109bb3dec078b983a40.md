

```
<p>Page content goes here.</p>
</div><!-- /content -->
<div data-role="footer">
<h4>Page Footer</h4>
</div><!-- /footer -->
</div><!-- /page -->
```

设置好 data roles 并包含 jQuery mobile JS 文件后，应用会渲染出带有可滚动内容区域的页眉和页脚，无需开发者进行更多交互。

## Sencha Touch

Sencha Touch 是一个用于创建 HTML5 应用程序的 MVC 框架。它可以与 PhoneGap 一起用于 iOS、Android 和 BlackBerry 应用。当 Sencha Touch 与 PhoneGap 结合使用时，可以用于创建外观原生的应用程序。要使用 Sencha Touch，您需要从 http://www.sencha.com/products/touch/ 获取免费下载。之后，您可以将 Sencha Touch SDK 包含在 PhoneGap 项目的 www 文件夹中的 lib 文件夹内。

Sencha Touch 项目的惯例是在 PhoneGap 项目的 www 文件夹内包含 models、views、controllers 和 lib 文件夹。app 文件包含 app.js 文件，其中包含 Sencha Touch 的启动事件。Sencha 项目需要在触发前同时等待 Sencha 启动事件和 PhoneGap 的 device ready 事件。您可以通过在 Sencha 启动事件中设置 launched 属性来检查这一点。然后在 mainLaunch 函数内，您可以通过检查此属性来确保框架已加载，如以下代码所示。

```
Ext.regApplication({
    name: "app",
    launch: function() {
        this.launched = true;
        this.mainLaunch();
    },
    mainLaunch: function() {
        if (!device || !this.launched) {console.log('main Not Ready'); return;
        }
        console.log('mainLaunch');
    }
});
```

您可能已经注意到这会调用 mainLaunch 两次——一次在 ondeviceready 上，一次在 launch 上，mainLaunch 函数会继续执行到第二次调用。

然后您可以将其与 MVC 模式一起用于创建数据层，并使用它们将数据显示回给用户。从文档中的列表示例中，您可以看到 Sencha Touch 应用程序的 Android 版和 iPhone 版之间的差异。图 11-25 显示了使用 Sencha Touch 创建并在 iOS 和 Android 上渲染的示例 UI。同样，请注意 UI 与 iOS 界面非常相似。

## XUI

XUI 是一个专门为移动设备构建的开源 JavaScript 库。它包含 jQuery 功能的一个子集，但占用空间要小得多。Brian Leroux（为 PhoneGap 项目工作于 Nitobi 的人员）于 2008 年启动了 XUI 项目。XUI 提供使用 CSS3 样式选择器的选择器。例如，要在 XUI 中获取元素，您可以使用以下代码选择 liTest 项目并将文本设为红色：

```
$x$('liTest').css({'color':'red'});
```

XUI 还让您可以访问事件。您可以访问的事件之一是按钮单击事件，它接受一个回调。您可以选择一个按钮并将 buttonPressed 函数分配给单击的回调。当按钮被按下时，buttonPressed 函数会执行：

```
<body>
<button id="buttonTest" >Press For Alert</button>
</body>

function onDeviceReady(){
x$('buttonTest').click(buttonPressed);
}

function buttonPressed(){
alert('Button Pressed');
}
```

XUI 还可以使用转换来修改 DOM 上元素的 CSS 属性。它会获取新的 CSS 样式，并根据指定的持续时间应用转换。它还有一个可选回调，在转换完成后调用。

```
$x$('liTest').tween({ color:'blue', duration:1500 }, function() {
alert('done!');
});
```

XUI 还有一个 XmlHttpRequest (XHR) 函数，用于从对 JSON 服务的调用中返回对象。这些调用接受一个请求字符串、一个用于成功的回调函数、要传递的标头以及一个用于错误的回调：

```
$x().xhr(requestString, {
callback: successFunction,
headers: [{name:'Accept',
value: 'application/json'}],
error: function(){alert('Error ');
} );
```

![](img/a2ee65fa12dec630c30eee1873b57f84_358_0.png)

图 11-25：iPhone Sencha 列表

![](img/a2ee65fa12dec630c30eee1873b57f84_359_0.png)

图 11-26：将项目 0 设置为 * 的外部主机

要为 iPhone 调用外部服务，您需要将服务添加到 PhoneGap.plist 文件的外部主机中。为调试启用外部服务的最简单方法是将 * 通配符添加到外部主机，如图 11-26 所示。

请求字符串中的数据会放置在成功回调的 responseText 变量中。然后可以使用 JavaScript 的 eval 函数对其进行解析，该函数将 XML 转换为可用于从 JSON 响应中获取项目的项目数组。

```
function successFunction(){
    var dataItems = eval("("+this.responseText +")").d;
    for (var i = 0; i < dataItems.length; i++) {
        console.log(dataItems[i].Name);
    }
}
```

## LawnChair

LawnChair 是一个用于在轻量级应用程序中实现数据持久化存储的 JavaScript 库。由于 LawnChair 的轻量级特性，其主要目标是移动 HTML5 应用程序。要使用 LawnChair，您需要设置一个数据存储：

```
var store = new Lawnchair({name:'testing'}, function(store) {});
```

获得存储后，您可以创建一个带有键的对象，然后将该对象放入存储中：

```
var me = {key:'adam', lastName:'Ryder'};
store.save(me);
```

现在对象已存储，您可以使用键从存储中检索它：

```
store.get('adam', function(item) {
    alert(item.lastName);
});
```

这将获取对象并弹出对象中的 lastName 项目。LawnChair 很小，仅 8 K 大小。这使其非常适合打包到 PhoneGap 中，因为它在设备上不会占用太多空间。

## 在 PhoneGap 中构建 Derby 应用

Derby App 的理念是在本书涵盖的所有移动平台上构建相同的应用程序。PhoneGap 版本与您迄今构建或将在未来章节中构建的其他版本非常相似。

要求是提供两个页面：一个列出所有球队/联赛，另一个列出所有球员。选择联赛/球队时，应用程序会显示该球队的名单。选择球员时，会显示该球员所属的球队及其号码。

在 Derby App 中要做的第一件事是创建一个占位符，用于保存所有 Derby 球队的列表。您在 index.html 页面上设置此项：

```
<div id="wrapper">
    <div id="scroller">
        <ul>
            <div/>
        </div>
    </div>
</div>
```

您已在滚动容器内设置了带有无序列表的包装器。您需要为 PhoneGap 的 device ready 事件添加监听器，并在 onLoad 函数中回调 onDeviceReady 函数。

您还需要为 touchmove 事件添加监听器以阻止默认的 touchmove 行为。然后您可以使用 iScroll 库来控制屏幕的移动：

```
function onLoad() {
    document.addEventListener('touchmove', function (e) { e.preventDefault(); }, false);
    document.addEventListener('deviceready', onDeviceReady, false);
}
```

连接好 onDevice 事件后，您现在可以从 Derby 名称服务请求数据。为此，创建一个名为 OData.js 的文件来处理对 oData Derby Names Web 服务的所有请求。此 OData.js 文件需要包含在您的 index.html 标头中。OData.js 文件有一个 getData 函数，接受请求字符串和 successFunction 回调。实际请求是使用 XUI 的 xhr 函数发出的，它会调用成功函数并将请求字符串的结果传递给该函数。

```
function OData() {
    this.getData = function (requestString, successFunction) {
        xui().xhr(requestString, {
            callback: successFunction,
            headers: [{name:'Accept',
            value: "application/json"}],
            error: function(){alert('Error ');});
        });
    };
}
```

接下来，设置一个 DerbyService 函数，它包含所有服务调用，构建请求字符串并将其发送到 OData 函数。DerbyService 中的调用包含获取联赛的函数并接受回调。

```
function DerbyService() {
    this.HostName = 'http://derbynames.gravityworksdesign.com';
    this.BaseServiceUrl = this.HostName + '/DerbyNamesService.svc/';
    this.odataService = new OData();
    this.searchAllLeagues = function (successFunction) {
        var serviceString = this.BaseServiceUrl + 'Leagues?$top=50';
```

