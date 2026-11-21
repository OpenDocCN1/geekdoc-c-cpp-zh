

Angular 指令 ng-click 用于将按钮中的代码绑定到应用中的方法。

### 清单 25.2 使用 Angular-Ionic 构建的 tab-chats.html 模板页面

单击此处查看代码图像

```html
<ion-view view-title="Chats">
<ion-content>
<ion-list>
<ion-item class="item-remove-animate item-avatar item-icon-right"
ng-repeat="chat in chats" type="item-text-wrap"
href="#/tab/chats/{{chat.id}}">
<img ng-src="{{chat.face}}">
<h2>{{chat.name}}</h2>
<p>{{chat.lastText}}</p>
<i class="icon ion-chevron-right icon-accessory"></i>
<ion-option-button class="button-assertive"
ng-click="remove(chat)">
Delete
</ion-option-button>
</ion-item>
</ion-list>
</ion-content>
</ion-view>
```

清单 25.2 中显示的页面由 app.js 内的 Angular UI 路由器加载。加载此页面的代码如下。请注意，它使用 url 路由 (/chats) 通过 templateUrl 指向实际页面，然后使用 controller 将控制器绑定到模板。

单击此处查看代码图像

```javascript
.state('tab.chats', {
url: '/chats',
views: {
'tab-chats': {
templateUrl: 'templates/tab-chats.html',
controller: 'ChatsCtrl'
}
}
})
```

这是大多数 Angular 和 Ionic Cordova 应用程序的标准构建方式。在本章余下部分构建选项卡模板的过程中，我们将进一步研究这种应用模式。

## 重建示例应用

我们现在将讨论构建前一节中创建的基本示例应用。请回想，此应用允许用户输入关于跑步或骑行的详细信息，然后跟踪这些详细信息。您将看到，我们可以使用 Ionic、Angular 和 Cordova 快速构建此应用的更全功能版本。

## 开发整体应用结构

应用结构由 Ionic 的选项卡模板提供。但是，我们希望用自己的应用特定内容替换模板中使用的页面、图标和导航。一旦拥有此结构，就可以开始构建应用。以下将引导您完成此过程：

- 1. 从前一节中设置好的 Visual Studio 项目开始（已转换为使用 Ionic 选项卡模板的 Visual Studio Cordova 空白项目）。在解决方案资源管理器中，导航到 www/templates 目录。此目录包含由 Angular UI 路由加载的视图模板。删除此目录中的每个 .html 文件，但 tabs.html 除外。我们将创建自己的页面。

- 2. 通过在解决方案资源管理器中右键单击目录并选择“添加，新建项”，将以下页面添加到 templates 目录：tab-about.html、tab-calculate.html、tab-log.html。打开每个新页面并删除内容。在标记中添加简单的 Ionic 指令，以在运行应用程序测试时显示页面标题。此标记可能如下所示。（将 [PageName] 替换为模板的实际名称。）

单击此处查看代码图像

```html
<ion-view view-title="My Run / My Ride - About">
  <ion-content class="padding">
    <div class="item item-body">
      <h1>[PageName]</h1>
    </div>
  </ion-content>
</ion-view>
```

- 3. 打开 tabs.html 文件。此文件定义屏幕底部的图标（参见图 25.16）并设置选项卡之间的导航。它使用 Ionic 创建的 Angular 指令 <ion-tab> 来实现。按如下所示编辑此文件，以指向我们选项卡的名称并使用新图标。（有关 Ionic 图标和颜色的提示，请参见以下内容。）

单击此处查看代码图像

```html
<ion-tabs class="tabs-icon-top tabs-dark">
  <!--- calculate tab -->
  <ion-tab title="Calculate" icon-off="icon-ios-calculator-outline"
    icon-on="icon-ios-calculator"
    href="#/tab/calculate">
    <ion-nav-view name="tab-calculate"></ion-nav-view>
  </ion-tab>
  <!--- log tab -->
  <ion-tab title="Log" icon-off="ion-ios-analytics-outline"
    icon-on="ion-ios-analytics"
    href="#/tab/log">
    <ion-nav-view name="tab-log"></ion-nav-view>
  </ion-tab>
  <!-- about tab -->
  <ion-tab title="About" icon-off="ion-ios-information-outline"
    icon-on="ion-ios-information"
    href="#/tab/about">
    <ion-nav-view name="tab-about"></ion-nav-view>
  </ion-tab>
</ion-tabs>
```

- 4. 请注意，在前面的标记中，每个选项卡都包含指向命名页面的 href 属性。此名称由 Angular UI 路由器翻译以加载正确的模板。打开 scripts/app.js 并修改 .config 方法的内容，以根据选项卡 url 指向当前模板。以下显示了一个示例。

单击此处查看代码图像

```javascript
.config(function ($stateProvider,
    $urlRouterProvider) {
    //Ionic uses the AngularUI router, which uses the
    //concept of states.
    //Learn more here: https://github.com/angular-
    //ui-router.
    //Set up the various states where the app can be.
    //Each state's controller can be found in
    //controllers.js.
    $stateProvider

    //Set an abstract state for the tabs
    //directive.
    .state('tab', {
        url: "/tab",
        abstract: true,
        templateUrl: "templates/tabs.html"
    })

    //Each tab has its own nav history stack:

    .state('tab.calculate', {
        url: '/calculate',
        views: {
            'tab-calculate': {
                templateUrl: 'templates/tab-calculate.html',
                controller: 'CalculateCtrl'
            }
        }
    })

    .state('tab.log', {
        url: '/log',
        views: {
            'tab-log': {
                templateUrl: 'templates/tab-log.html',
                controller: 'LogCtrl'
            }
        }
    })

    .state('tab.about', {
        url: '/about',
        views: {
            'tab-about': {
                templateUrl: 'templates/tab-about.html',
                controller: 'AboutCtrl'
            }
        }
    });
```

```javascript
//If none of the above states is matched, use
//this as the fallback.
$urlRouterProvider.otherwise('/tab/calculate');
```

- 5. 为应用程序设置默认控制器。打开 scripts 文件夹中的 controller.js 文件。删除内容并用以下 JavaScript 替换。您现在每个页面模板都有一个 AngularJS 控制器。请注意，我们目前尚未使用这些控制器；我们只是为以后定义它们。

单击此处查看代码图像

```javascript
angular.module('starter.controllers', [])

.controller('CalculateCtrl', function ($scope) {
})

.controller('LogCtrl', function ($scope) {
})

.controller('AboutCtrl', function ($scope) {
});
```

- 6. 打开 services.js 并删除示例内容。将以下 JavaScript 添加到此文件。请记住，AngularJS 服务通常用于获取和保存应用程序的数据。我们将稍后使用它来定义实际跑步/骑行日志的数据。

单击此处查看代码图像

```javascript
angular.module('starter.services', [])

.factory('Log', function() {
});
```

您现在可以运行修订后的应用程序模板。您的应用应如图 25.17 所示。我们现在可以开始构建每个页面模板的实际内容。在此过程中，我们将一次构建一个模板视图。但是，在讨论特定视图（或模板中的选项卡）时，我们还将涵盖支持控制器和服务代码（如果需要）。让我们开始吧。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1226_0.png)

图 25.17 Cordova 示例的新定义应用结构。

### 提示：Ionic 图标和颜色

Ionic 提供一个图标库。您可以从 ionicicons.com 查看可用的图标。您可以按名称搜索此库。当然，您可以使用另一个图标库（外面有很多）或创建自己的自定义图标。

还要注意，我们通过在外部元素 <ion-tabs> 上设置 tabs-dark 样式类，更改了 tabs.html 模板的整体配色方案。Ionic 为选项卡、按钮等项目提供了许多默认样式。您可以在 ionicframework.com/docs/components/ 上找到有关这些内容的更多信息。

## 计算选项卡

我们现在已拥有应用程序的基本结构。我们可以从应用程序的主页面 tab-calculate.html 开始构建功能。此页面使用 Ionic 构建一个表单，以允许用户输入其数据。它有一个 Calculate 按钮来计算配速。然后用户可以决定将数据保存到日志中。保存后，我们会显示一个 Ionic 弹出对话框，指示数据已保存。以下将引导您了解此模板及相关代码：

- 1. 从本章迄今构建的项目模板开始。或者，本书的源代码包含在文件夹“Cordova Ionic Sample - App Structure”中配置到此起始点的模板。

- 2. 打开 tab-calculate.html 页面（来自 www/templates），并用清单 25.3 中所示的标记替换。请注意结合标准 HTML 使用 Ionic 标记元素。我们已包含行号，以便轻松指出标记中的一些事项。

**- 第 03 行**—请注意 Angular 控制器定义 ng-controller="CalculateCtrl"。

**- 第 10 行和第 14 行**—<input> 标签使用 Angular ng-model 绑定到您将在 CalculateCtrl 中定义的 $scope.entry 对象。

请注意，Ionic 为构建表单提供了许多选项。在这里，我们通过将第 8 行和第 12 行中 <label> 元素的类设置为 item item-input item-stacked-label，采用“堆叠标签”方法。

**- 第 17 行**—Calculate 按钮绑定到您将在 CalculateCtrl 中编写的名为 calculatePace() 的方法。它使用 Angular ng-click 指令来实现此目的。

Ionic 提供多种选项来创建各种大小、形状和颜色的按钮。在这里，我们将第 18 行中的按钮类设置为 button button-block button-calm。第一个样式表示它具有按钮的外观。第二个样式 button-block 表示按钮应填满容器的宽度。最后一个样式 button-calm 根据 Ionic 主题设置按钮的颜色。当然，我们可以使用小按钮（或任何数量的按钮类型）代替。

