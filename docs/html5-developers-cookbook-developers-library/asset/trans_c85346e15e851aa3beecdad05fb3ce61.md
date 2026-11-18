
## 高级配方：使用 watchPosition 跟踪移动位置

访问者使用的浏览器在许多情况下将是基于移动设备的。看到人们在街道上行走、乘坐地铁，或在获取周围环境或位置信息时四处移动，这并不罕见。getCurrentPosition 方法在调用时仅提供一次位置对象。然而，当一个人四处移动时，能够“跟踪”位置将非常有用。这时，Geolocation API 的两个新方法 watchPosition 和 clearWatch 就派上用场了。

watchPosition 方法与 getCurrentPosition 非常相似，并采用相同的参数。调用 watchPosition 方法时，浏览器将创建一个后台任务，并将监视进程的引用 ID 作为返回值提供。后台任务将检索当前位置，将位置发送到成功回调，然后设置一个定时器来监视位置。每次定时器触发并检索到新位置时，都会比较该位置，看其是否“显著”不同。如果新位置与上一次位置显著不同，则将使用新位置信息调用成功回调函数。该过程将继续运行，直到使用监视 ID 作为参数调用 clearWatch 方法，或者关闭浏览器标签页或窗口（在 iPhone 等移动平台上，这可能发生在浏览器也被发送到后台时）。以下分别是 watchPosition 和 clearWatch 方法的接口：

```
long watchPosition (successCallback [, errorCallback [, positionOptions]])
```

watchPosition 方法的参数如下：

- successCallback: 浏览器识别到新位置时要执行并将位置对象传递给的函数
- errorCallback: (可选) 用于处理发生的任何错误的函数
- options: (可选) 用于处理位置检索方式的选项对象

```
clearWatch (watchId)
```

clearWatch 方法的参数如下：

- watchId: 要结束的监视进程的 long 型 ID 引用

在本配方中，你将使用 watchPosition 方法检索浏览器的位置，并在位置与上一个标记相差超过四分之一英里时，在地图上添加一个新标记。本配方的视口在 meta 标签中设置为 iPhone 宽度，并配合 CSS 样式，以便该配方可以在 iPhone 上轻松运行以在地图上显示移动情况。点与点之间将连接一条线，以显示过去点的轨迹，地图将以最后显示的点为中心。当用户单击 Clear Watch 按钮时，监视进程将结束。

通过检查与上一个点的距离，这使你在人携带移动设备移动时能够保持地图相对整洁。但是，如果你在较小的规模上工作，例如城市导航，四分之一英里的差异可能太大；如果你使用的是快速交通工具，四分之一英里可能不够大。此差异检查将基于你自己的需求，但本配方展示了如何在位置变化时使用一些快速距离计算来过滤位置点。

- 1. 创建带有 Start Watch 和 Clear Watch 按钮的 HTML 页面，如清单 10.4 所示。
- 2. 包含带有 geometry 库的 Google Maps JavaScript API V3 Overlay 脚本，以及将保存监视 ID、地图、折线和最后纬度/经度坐标的全局变量。
- 3. 在脚本中添加 initMap 函数，并将 load 事件设置为启动 initMap 函数。
- 4. 添加 startWatch 和 clearWatch 函数。
- 5. 添加 successCallback 和 errorCallback 函数。

## 清单 10.4 使用 watchPosition 跟踪你的路径

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width; initial-scale=1.0; maximum-scale=1.0; user-scalable=0;" />
<title>10.4 Leaving My Mark</title>
<style>
#container {
width:300px;
}
#mapCanvas {
width:300px;
height:200px;
border-style:solid;
border-width:2px;
margin: 22px 0;
}
#btnMap {
float:left;
}
#location {
    float:right;
}
.numDistance {
    text-align:right;
}
</style>
<script type="text/javascript" src="http://maps.google.com/maps/api/js?sensor=false&libraries=geometry"></script>
<script type="text/javascript">
// declare our variables
var watchId; // our watchposition process id
var map; // our map
var poly; // our polyline for marking our path
var lastLatLng; // the last lat and lng coordinate

// set constant for miles for computeDistanceBetween method
var comEarthMi = 3963.19;

// initialize our map
function initMap() {

// add the button listeners
var btnStartWatch = document.getElementById('startWatch');
var btnStopWatch = document.getElementById('stopWatch');
btnStartWatch.addEventListener('click', startWatch, false);
btnStopWatch.addEventListener('click', stopWatch, false);

// set initial position to new york and create map
lastLatLng = new google.maps.LatLng(40.7141667,-74.0063889); // new york
var myOptions = {
    zoom: 14,
    center: lastLatLng,
    mapTypeId: google.maps.MapTypeId.ROADMAP
}
map = new google.maps.Map(document.getElementById('mapCanvas'), myOptions);

// set our polyline for showing the path
var polyOptions = {
    strokeColor: '#00FF00',
    strokeOpacity: 1.0,
    strokeWeight: 3
}
}

poly = new google.maps.Polyline(polyOptions);
poly.setMap(map);
)

// success handler for geolocation watch position
function successCallback(position) {
// get our latitude and longitude
var poslat = position.coords.latitude;
var poslng = position.coords.longitude;
// create a new google maps latlng object
var newlatlng = new google.maps.LatLng(poslat,poslng);
// calculate distance from last point
var distFromLast =
google.maps.geometry.spherical.computeDistanceBetween(newlatlng,
lastLatLng, comEarthMi);
// verify distance greater than a quarter of a mile
if (distFromLast > 0.25) {
// get the polyline path array
var path = poly.getPath();
// Add the new coordinate to our path array
path.push(newlatlng);
// Add a new marker at the new coordinate
var marker = new google.maps.Marker({
position: newlatlng,
title: '#' + path.getLength(),
map: map
});
// recenter the map on the new coordinate
map.setCenter(newlatlng);
// update the display
document.getElementById('myPosLat').innerHTML = poslat.toFixed(8);
document.getElementById('myPosLng').innerHTML = poslng.toFixed(8);
document.getElementById('watchStatus').innerHTML = 'Updated Position (' +
path.getLength() + ')'; // set our last coordinate to the new coordinate
lastLatLng = newlatlng;
}
}

// error handler for geolocation watchposition
function errorCallback(error) {
    // initialize our error message
    var errMessage = 'ERROR : ';
    var divWatchStatus = document.getElementById('watchStatus');
    // based on the error code parameter set the message
    switch(error.code) {
        case error.PERMISSION_DENIED:
            errMessage += 'User did not share geolocation data.';
            break;
        case error.POSITION_UNAVAILABLE:
            errMessage += 'Could not detect current position.';
            break;
        case error.TIMEOUT:
            errMessage += 'Retrieving position timed out.';
            break;
        default:
            errMessage += 'Unknown error.';
            break;
    }
    // update our status
    divWatchStatus.innerHTML = errMessage;
}
// button start watch handler
function startWatch() {
    var divWatchStatus = document.getElementById('watchStatus');
    // verify geolocation is available
    if (navigator.geolocation) {
        // make sure only one watch
        if (watchId == null) {
            // set our position options
            // maximum age 40 seconds
            // timeout of 20 seconds
            // enhanced accuracy on for mobile
            var posOptions = {maximumAge:40000,
                timeout:20000,
                enableHighAccuracy: true }
</script>
```
