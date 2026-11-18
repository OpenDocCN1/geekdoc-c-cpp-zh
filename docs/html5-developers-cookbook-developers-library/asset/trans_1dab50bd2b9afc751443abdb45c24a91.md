

```javascript
// start our watch
watchId = navigator.geolocation.watchPosition(successCallback,
    errorCallback,
    posOptions);

// update our status
divWatchStatus.innerHTML = 'Watching Location ('+watchId+')';
})
```

```javascript
} else {
// update status that geolocation is not available
divWatchStatus.innerHTML = 'Geolocation Not Supported';
}
```

```javascript
// button stop watch handler
function stopWatch() {
// verify that we have a watch currently on
if (watchId !== null) {
// clear our watch
navigator.geolocation.clearWatch(watchId);

// set the watchId flag to null
watchId = null;

// update our status
document.getElementById('watchStatus').innerHTML = 'Off';
}
}
```

```javascript
// Initialize the page
window.addEventListener('load',initMap,false);
```

```html
</script>
</head>
<body>
<div id="container">
<div id="mapCanvas"></div>
<div id="btnMap">
<button id="startWatch">Watch > Start Watch</button>
<button id="stopWatch">Stop Watch</button>
</div>
<div id="location">
<table id="status">
<tr>
<td>Latitude:</td>
<td class="numDistance"><div id="myPosLat"></div></td>
</tr>
<tr>
<td>Longitude:</td>
<td class="numDistance"><div id="myPosLng"></div></td>
</tr>
<tr>
<td colspan="2"><div id="watchStatus"></div></td>
</tr>
</table>
</div>
</div>
</body>
</html>
```

让我们详细看看清单 10.4。当页面加载时，会调用 initMap 函数并初始化页面上的地图。我们选择了纽约市的坐标，但你可以轻松设置地图的不同起始中心，或者仅在监视开始时加载地图。在 initMap 中，你在地图上方创建一个多边形线图层，这将允许你连接来自监视的坐标并向查看者显示“路径”。地图现在已初始化，你可以开始监视位置。

首先，点击或轻触“开始监视”按钮。像往常一样，系统会要求你确认是否要共享位置信息。点击后，将调用 startWatch 函数。在 startWatch 函数中，你通过检查全局监视 ID 变量来确认没有已运行的监视进程。这可以防止启动多个监视进程。然后你设置位置选项并调用 watchPosition 方法。watchPosition 的返回值（监视 ID）随后存储在 watchId 变量中，以便你稍后使用 clearWatch 停止该进程。

当 watchPosition 返回位置对象时，你提取纬度和经度属性，创建一个纬度和经度对象，然后使用 Google 的 computeDistanceBetween 方法计算与上一组纬度和经度坐标之间的距离。在此情况下，你将新坐标、上一坐标和一个常量值传递给该方法，告知函数你希望返回值以英里为单位。然后你检查该距离，看其是否超过四分之一英里，以免在地图上添加过多标记。如果下一个点的距离超过该距离，则将新坐标推入多边形路径点数组并添加一个新标记。将坐标推入数组会更新地图上的线条，因此每添加一个新点，路径就会增长，显示你曾去过的地方，如图 10.4 所示。

本示例展示了如何访问浏览器的位置，并在位置变化时收到通知。此信息可用于多种应用，包括与基于位置的服务数据库集成，例如 Yahoo 查询语言和 Google Places 的测试版，以显示附近的感兴趣地点。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_287_0.png)

图 10.4 使用坐标点增长路径

### 注意

使用设备（尤其是移动设备）并检索地理位置信息时，需要考虑的一点是，持续检索设备信息会加速设备电池的使用。在设计应用程序时应考虑到这一点，并且仅在需要时使用，以尽量减少电量消耗。

### 摘要

地理位置 API 提供了一个简单的接口，用于向网站和应用程序添加特定于位置和位置感知的功能。可以设计的解决方案包括：

- 显示特定于位置的信息
- 近距离感知
- 动态调整区域设置，例如语言和货币
- 地图和路线集成
- 将数据、图片和其他项目与位置信息进行地理标记

在本章中，你学习了 getCurrentPosition、watchPosition 和 clearWatch 方法，以及这些方法的成功和错误回调。可能性是无限的，现在浏览器中拥有此选项令人兴奋。

## 客户端存储

访客浏览器中信息的持久化在历史上一直局限于 Cookie 中的键和值。Cookie 存储在大小和结构上都有限制，并且 Cookie 会随每个请求传递到相应的网站，造成不必要的开销。如果某些数据集可以在本地存储和检索，而不是每次使用时都由 Web 服务器检索，那么 Cookie 存储可以改善用户体验。在 HTML5 中，添加了两种客户端存储设施：Web 存储（包括会话存储和本地存储）以及数据库存储。在本章中，你将了解这些新的客户端存储选项，并通过一些示例开始在浏览器中本地存储数据。

### 客户端存储概述

要开始讨论新的存储 API，让我们先看看浏览器中以前可用于本地存储信息的内容。通常，要存储可以在访客浏览器中稍后检索的信息，你必须创建一个 Cookie。存储的信息可能包括用户偏好、表单信息、用户密钥或类似内容。但是，Cookie 存储限制在大约 4KB，仅包含简单的键/值对，并且通过随每个请求向服务器发送 Cookie 来增加开销。

HTML5 提供的会话和本地 Web 存储选项与 Cookie 类似，其结构为键/值格式，其中字符串值可以分配给基于字符串的键。可以通过在存储对象中请求相应的键来访问会话或本地存储中的值。会话和本地选项之间的区别仅在于对象在访客会话中的作用域。在会话存储中，数据仅针对与网站的特定会话存储。一旦会话结束（例如通过关闭浏览器窗口或标签页），存储将被删除。当用户返回时，会话存储将为空。如果你希望数据在会话之间可用（无论是同时在另一个窗口中，还是在稍后日期的新会话中），则可以使用本地存储，即使关闭当前会话后，本地存储也会持续存在。

键/值对限制了存储更复杂信息的能力（或至少使其变得困难）。因此，添加了第三种存储类型，以提供类似于服务器端通常使用的数据存储：数据库存储。数据库存储利用 SQLite 数据库或 IndexedDB，允许你存储更复杂的数据对象，如本章后面所示。与本地存储一样，数据库存储也会跨会话持续存在。你在网站或应用程序中使用的存储机制取决于需要存储的信息类型、数据的作用域以及需要数据持续存在的时间。表 11.1 提供了一种快速确定适当存储类型的方法。

### 数据安全

讨论数据存储时，也必须讨论安全性。就像在 Web 应用程序的服务器存储中存储信息一样，类似的安全准则也应应用于客户端的数据库存储。这一点尤其重要，因为与你可以控制防火墙、用户、密码和其他安全功能的服务器不同，访客的浏览器位于即时网络之外。因此，更加重要的是要警惕客户端浏览器中存储了什么以及如何存储。加密可能是需要考虑的问题，具体取决于你存储的数据，但如果你考虑对数据进行加密，你可能需要重新考虑是否应该首先存储它。

HTML5 中的存储选项采用“基于源”的安全性，将对会话、本地和数据库客户端存储的访问限制为与创建存储的同一域中源自的页面。这样一来，其他站点或应用程序的页面无法访问数据。但是，“源”安全性实现使用页面的源作为访问会话和本地存储中键/值对列表的决定性因素。因此，存储可能会暴露给嵌入式脚本。这使得了解你在页面中使用的外部文件的行为变得更加重要。

> **注意**
> 
> 使用本地、会话或数据库对象存储的数据仅限于访客当时使用的特定浏览器。如果用户使用不同的浏览器或不同的计算机返回你的网站或应用程序，则无法访问该存储。如果你希望数据在任何地方都可访问，仍然需要将其存储在数据库服务器或云端。

| 存储 | 格式 | 作用域 | 持久性 |
|---|---|---|---|
| 会话 | 键/值 | 仅会话 | 仅会话 |
| 本地 | 键/值 | 跨会话 | 跨会话 |
| 数据库 | 结构化 | 跨会话 | 跨会话 |

