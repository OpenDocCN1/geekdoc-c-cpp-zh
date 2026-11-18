

```javascript
// success callback function for getCurrentPosition
function geoSuccess(position) {

// get reference to result div
var myLocationDiv = document.getElementById('myLocation');

// retrieve our lat and long coordinates
var poslat = position.coords.latitude;
var poslng = position.coords.longitude;
var posAccuracy = position.coords.accuracy;

// display the coords and timestamp object fields
myLocationDiv.innerHTML = 'Lat: ' + poslat + ', Lng: ' + poslng +
'<br>Accuracy: ' + posAccuracy;

// create a google map latlng out of our coordinates
var mylatlng = new google.maps.LatLng(poslat, poslng);

// set our options for our map using our latlng as the center
var myOptions = {
zoom: 14,
center: mylatlng,
mapTypeId: google.maps.MapTypeId.ROADMAP
}

// create our google map instance
var map = new google.maps.Map(document.getElementById('mapCanvas'), myOptions);

// add our marker for our location
var marker = new google.maps.Marker({
position: mylatlng,
map: map
});

// create our info window text
var infotext = '';
infotext = poslat + ', ' + poslng + '<br>Accuracy: ' + posAccuracy;
if (position.address) {
infotext += '<br>' + position.address.city + ', ' + position.address.region;
}

// create the info window and set the text
var infowindow = new google.maps.InfoWindow();
infowindow.setContent(infotext);
infowindow.open(map, marker);

}
```

```javascript
// error handler for getCurrentPosition
function geoErrorHandler(error) {
  // initialize our error message
  var errMessage = 'ERROR: ';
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
  // display the error to the user
  document.getElementById('myLocation').innerHTML = errMessage;
}

// function called from button click to find position
function mapMe() {
  var mylocationDiv = document.getElementById('myLocation');
  // check for geolocation support
  if (navigator.geolocation) {
    // make asynchronous getCurrentPosition call
    navigator.geolocation.getCurrentPosition(geoSuccess, geoErrorHandler);
    myLocationDiv.innerHTML = 'Retrieving your location...';
  } else {
    // geolocation not supported
    mylocationDiv.innerHTML = 'Geolocation API Not Supported';
  }
}
// Initialize the page
window.addEventListener('load',init,false);
</script>
</head>
```

```html
<body>
<div id="container">
<div id="mapCanvas"></div>
<div id="btnMapMe">
<button id="mapMe">Map Me</button>
</div>
<div id="myLocation"></div>
</div>
</body>
</html>
```

当您单击“Map Me”按钮时，将调用 mapMe 函数。与之前一样，您会检查 Geolocation API 是否可用，如果可用，则执行 getCurrentPosition 方法。如果 getCurrentPosition 成功，则会调用 geoSuccess 函数，并检索坐标，在 myLocation div 中显示，然后用于创建带有标记和信息窗口的 Google 地图实例。结果将类似于图 10.2，但显示的是您的位置。

在 getCurrentPosition 方法调用中，您添加了第二个参数，即名为 geoErrorHandler 的错误处理程序。位置方法可能返回的以下错误：

- PERMISSION_DENIED (1): 请求失败，因为用户未授权使用位置信息。
- POSITION_UNAVAILABLE (2): 浏览器无法确定设备的位置。
- TIMEOUT (3): 如果提供了 timeout 属性且超时长度已过，则返回此错误。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_271_0.png)

纬度: 42.7741618, 经度: -71.0834444
精度: 34

图 10.2 在 Google 地图上显示您的位置

错误处理程序允许您捕获返回的错误并采取适当措施。常见的错误 PERMISSION_DENIED 是由于用户未授予页面上 Geolocation API 调用所需信息的访问权限而导致的。要查看此错误，请重新加载页面，当浏览器要求您允许访问位置信息时，选择不共享或禁止访问您的位置。将调用错误处理程序 geoErrorHandler，并向其传递一个位置错误对象。该位置错误对象在我们的代码中名为 error，将包含两个属性：code 和 message。先前显示的 code 是定义错误类型的数值常量，而 message 可能包含一个可选的字符串消息，供您作为开发人员了解错误发生的原因。在此情况下，由于用户已拒绝访问位置信息，将提供 PERMISSION_DENIED 错误代码，您可以显示自己的消息。

注意 Mozilla 为可能的错误代码添加了第四个值：UNKNOWN_ERROR (0)。当位置检索因未知原因失败且不被其他错误覆盖时，会提供此错误。在清单 10.2 中，switch 的 default 情况将捕获任何未知错误，包括 Mozilla 提供的 UNKNOWN_ERROR。在此情况下，错误对象的 message 属性对于确定错误原因可能更有帮助。

在此示例中，您将利用 Google Maps JavaScript API V3 Overlay 通过标记向用户显示其位置。与此标记关联，您还将打开一个包含其纬度和经度坐标的信息窗口。Mozilla 提供了一个名为 address 的附加位置属性，该属性不在 W3C 规范中。它提供坐标的物理位置。当然，此物理地址位置可能不准确，因为位置的精度可能太大，但当可用时，它省去了使用另一项服务对坐标进行反向地理编码的需要。在此示例中，如果 address 对象可用，您可以从中提取 city 和 region 属性，并将值追加到信息窗口。当提供该对象时，可用的 address 对象属性如下：

- city: 包含城市的 DOMString
- country: 包含国家/地区的 DOMString
- countryCode: 包含国家/地区代码的 DOMString
- county: 包含县的 DOMString
- postalCode: 包含邮政编码或 ZIP 代码的 DOMString
- premises: 包含场所的 DOMString
- region: 包含地区的 DOMString
- street: 包含街道名称的 DOMString
- streetNumber: 包含街道号码的 DOMString

如果 address 对象不可用，则可以使用 Google 提供的反向地理编码服务，如下一示例所示。在下一示例中，您将了解 getCurrentPosition 接口提供的三个选项，以及它们如何根据您的特定需求提供帮助。

## 中级示例：使用 PositionOptions 确定距离

此示例将首先使用 getCurrentPosition 定位浏览器的位置，然后计算到一组点的距离，对您的位置进行反向地理编码，并向查看者显示此信息。为了更好地控制提供的位置信息，您将使用 getCurrentPosition 方法的第三个参数 PositionOptions。

PositionOptions 是作为参数传递给 getCurrentPosition 方法的对象，允许您对方法的行为进行一定控制。这取决于您正在开发的应用程序类型，可能会很有帮助。例如，如果您正在为移动端开发一款基于位置的餐厅应用程序，那么返回位置的常规精度可能对于您的需求来说过于宽泛。您可以在 getCurrentPosition 的 PositionOptions 中设置三个选项，如表 10.3 所示。

> 注意
> 对于 PositionOptions 参数的 timeout 选项，在请求面板或对话框显示期间，用户授权访问位置信息所花费的时间不计入此数量。timeout 毫秒仅计算实际执行调用的时间。

表 10.3 PositionOptions 参数

| 选项 | 默认值 | 说明 |
| :--- | :--- | :--- |
| enableHighAccuracy | False，未启用 | (可选) 布尔值，用于告知浏览器如果为 true，则您希望设备能够提供的最准确位置。这可能取决于所使用的设备，可能是相同的位置。 |
| maximumAge | 0，允许任何年龄 | (可选) 返回的位置的最大年龄（以毫秒为单位），因为浏览器可能会缓存上一次位置以节省电池电量。 |
| timeout | 0，无超时 | (可选) 允许浏览器返回位置的最长时间（以毫秒为单位）。 |

