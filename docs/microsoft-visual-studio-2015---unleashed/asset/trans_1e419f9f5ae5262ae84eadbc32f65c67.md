

第 21 行—默认情况下，标识为 paceDisplay 的 `<div>` 设置为隐藏。当用户计算出有效配速时，将显示此元素。

第 22 行—此处的标记使用 `{{ pace }}` 绑定到 `CalculateCtrl` 中的 `$scope.pace`。

第 23 行—“保存到日志”按钮使用 `ng-click` 绑定到你将在 `CalculateCtrl` 内创建的 `addEntry()` 事件。

## 清单 25.3 tab-calculate.html 模板页面

单击此处查看代码图片

```
01 <ion-view view-title="My Run / My Ride">
02 <ion-content class="padding">
03 <div class="item item-body" ng-controller="CalculateCtrl">
04 <h1>Track My Pace</h1>
05
06 <!-- user input form -->
07 <div class="list">
08 <label class="item item-input item-stacked-label">
09 <span class="input-label">Distance/<span>
10 <input type="text" placeholder="miles" ng-model="entry.distance">
11 </label>
12 <label class="item item-input item-stacked-label">
13 <span class="input-label">Time</span>
14 <input type="text" placeholder="minutes" ng-model="entry.time">
15 </label>
16 </div>
17 <button id="btnCalc" ng-click="calculatePace()" class="button button-block button-calm">calculate</button>
18
19 <!-- pace calculation results -->
20 <div id="paceDisplay" style="display: none;">
21 <div class="pace">Your Pace: {{ pace }}</div>
22 </div>
23 </div>
24 </ion-view>
```

- 3. 编写使 tab-calculate 页面运行所需的支持代码。此代码将放入 `www/scripts/controllers.js` 中的 `CalculateCtrl` 定义内。清单 25.4 显示了带行号的代码。

以下内容将引导你了解此代码：

- **第 01 行**—使用 `$ionicPopup` 初始化控制器，它是 Ionic AngularJS 扩展（`ionicframework.com/docs/api/`）的一部分，用向用户显示弹出模式对话框。另请注意，Log 服务也随此控制器一起加载。

- **第 04–06 行**—这些行初始化页面使用的 `$scope` 项目。第 06 行调用 Log 服务以获取保存条目的列表。

- **第 08 行**—这是 `calculatePace()` 方法，基于计算按钮点击触发。请注意，它使用绑定来获取 `time` 和 `distance` 的值。然后，如果计算有效，它将显示 `paceDisplay <div>`。

- **第 22 行**—当用户点击要记录的给定项目的“添加”按钮时，`addEntry()` 方法将触发。请注意，我们在此未完全实现此方法。我们将在即将到来的章节中完成。它将调用 Log 服务从存储中获取数据。然后，该方法重置表单以便用户添加另一条目。最后，它调用 `showAlert()` 向用户显示项目已添加到日志的消息。

- **第 33 行**—在向日志添加项目后，`showAlert()` 方法向用户显示警报消息。

## 清单 25.4 controller.js 内的 CalculateCtrl 控制器

单击此处查看代码图片

```
01 .controller('CalculateCtrl', function ($scope,
$ionicPopup, Log) {
02
03 //Define overall scope.
04 $scope.entry = { distance: '', time: '' };
05 $scope.pace = {};
06 $scope.log = Log.all();
07
08 $scope.calculatePace = function () {
09 $scope.pace = '';
10 document.getElementById('paceDisplay').style.display = 'none';
11
12 //Get data from .entry and calculate.
13 var pace = ($scope.entry.time / $scope.entry.distance);
14
15 //If a number, show results.
16 if (!isNaN(parseFloat(pace)) && isFinite(pace)) {
17 $scope.pace = pace.toFixed(2);
18 document.getElementById('paceDisplay').style.display = 'block';
19     }
20   });
21
22   $scope.addEntry = function () {
23     //TODO: add the item to the log scope.
24
25     //Clear form; show success.
26     $scope.pace = '';
27     $scope.entry = { distance: '', time: '' };
28 document.getElementById('paceDisplay').style.display = 'none';
29     $scope.showAlert();
30
31   };
32
33   $scope.showAlert = function () {
34     var alertPopup = $ionicPopup.alert({
35       title: 'My Run / My Ride',
36       template: 'Item saved to log!'
37     });
38   };
39   };
40 })
```

- 4. 最后，从 scripts 文件夹打开 services.js。使用创建 Log 服务的代码替换其内容。目前，此服务应返回一个简单的日志项数组。它还应支持清除日志（我们将在 tab-log.html 页面上使用）。清单 25.5 显示了一个示例。请注意，我们将在即将到来的章节中替换此示例代码，以便从存储中保存和检索此数据。

## 清单 25.5 services.js 文件内容

单击此处查看代码图片

```
angular.module('starter.services', [])

.factory('Log', function() {
  //Fake data.
  var log = [
    {
      date: "Date: Sun Apr 05 2015",
      data: "Distance: 24, Time: 345, Pace: 14.38",
    },
    {
      date: "Date: Sun Apr 05 2015",
      data: "Distance: 24, Time: 345, Pace: 14.38"
    },
    {
      date: "Date: Sun Apr 05 2015",
      data: "Distance: 24, Time: 345, Pace: 14.38"
    },
    {
      date: "Date: Sun Apr 05 2015",
      data: "Distance: 24, Time: 345, Pace: 14.38"
    },
  ];

return {
all: function() {
return log;
},
clear: function () {
this.log = [];
}
};
});
```

现在可以运行应用程序并开始使用第一页。图 25.18 显示了表单的实际运行情况。请务必点击“保存到日志”按钮，以查看 Ionic 弹出窗口的行为。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1231_0.png)

图 25.18 tab-calculate.html 视图在 Ripple 模拟器中运行。

## 注意

目前，我们的应用程序仅根据用户交互隐藏或显示元素。请回顾，jQuery 包含为这些过渡添加动画的功能。当然，我们可以将 jQuery 包含在项目中以使用这些功能。但是，Ionic 正在努力提供一个动画库。在撰写本章时，它处于测试阶段。

## 日志选项卡

tab-log.html 页面将为用户提供所有保存的跑步/骑行条目列表。Ionic 提供了许多在列表中显示项目的选项，因为这是大多数移动应用程序的常见功能。这些选项包括带图标的列表、带按钮的列表、可点击的列表、有组织的列表以及更多内容。在此，我们创建一个简单列表，每个元素旁边都有一个图标。以下内容将引导你创建此页面模板。

- 1. 打开 tab-log.html。向页面添加标记，以使用 Angular 绑定显示 Ionic 列表。清单 25.6 显示了一个示例。行号仅供参考：

- 第 02 行—视图连接到 controllers.js 中的 LogCtrl。

- 第 03 行—“清除日志”按钮使用 ng-click 连接到 LogCtrl.clear() 方法。

- 第 07 行—在此，我们使用 ng-repeat 遍历 logItems 内的每个项目（来自 LogCtrl 内定义的 $scope）。

- 第 11 行和第 12 行—这些行使用 ng-bind 绑定到 logItem 对象的属性。

## 清单 25.6 tab-log.html 标记

单击此处查看代码图片

```
01 <ion-view view-title="My Run / My Ride - View Log">
02 <ion-content class="padding" ng-controller="LogCtrl">
03 <button type="button" ng-click="clear() " class="button button-block button-calm">
04 clear log
05 </button>
06 <div class="list" ng-repeat="item in logItems">
07 <div class="item item-icon-left">
08 <p>
09 <i class="icon ion-ios-calendar"></i>
10 <span ng-bind="item.date"></span></p>
11 <p>
12 <span ng-bind="item.data"></span></p>
13 </div>
14 </div>
15 </ion-content>
16 </ion-view>
```

- 2. 将代码添加到 controller.js 文件中以支持日志视图模板。清单 25.7 显示了一个示例。以下内容将按突出显示的行号引导你了解此代码：

- **第 01 行**—控制器使用 $ionicPopup Angular 扩展和 $log 服务进行初始化。

- **第 02 行**—控制器通过将 $scope.logItems 设置为服务调用 Log.all() 的结果来加载（参见清单 25.5）。

- **第 04 行**—clear() 方法使用确认对话框来验证用户是否要清除表单。如果是，我们将调用服务 Log.clear() 方法。

## 清单 25.7 controller.js 文件内的 LogCtrl 代码

单击此处查看代码图片

```
01 .controller('LogCtrl', function ($scope,
$ionicPopup, Log) {
02 $scope.logItems = Log.all();
03 $scope.clear = function () {
04 var confirmPopup = $ionicPopup.confirm({
05 title: 'My Run / My Ride',
06 template: 'Are you sure you want to clear your entire log?'
07 });
08 confirmPopup.then(function (res) {
09 if (res) {
10 //Clear the log.
11 $scope.logItems = Log.clear();
12 } else {
13 //Do nothing.
14 }
15 });
16 }
17 })
18 })
```

现在可以运行应用程序，并单击应用程序底部选项卡栏中的“日志”项目。请注意，表单加载了一些默认数据（来自清单 25.5 中定义的数据）。图 25.19 显示了一个示例。这显示了用户请求清除表单后的确认弹出窗口。请注意背景中的日志。

