
页面加载时，将调用 setLocation 函数，该函数将使用一组选项触发 getCurrentPosition 方法。收到调用后，您将使用纬度和经度坐标创建 Google 地图实例，对坐标进行逆地理编码，并计算到各个城市的距离。

- 1. 将 setLocation 方法调用添加到 body onload 属性，并添加 setLocation 函数，确保包含位置选项对象。
- 2. 更新 Google Maps JavaScript API V3 Overlay script 标签以加载用于距离计算的 geometry 库：
  `<script ...>`
- 3. 添加 reverseGeoCode 函数，该函数接受您的纬度和经度点，并从 Google 地理编码器检索地址信息。
- 4. 添加 calculateDistance 函数，该函数使用 computeDistanceBetween 计算到伦敦、纽约和旧金山的距离。
- 5. 更新 HTML body div 部分以镜像清单 10.3 中的内容，以包含一个容器，包括 mapCanvas、位置信息和城市距离 div。

## 清单 10.3 带位置选项的 getCurrentPosition

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>10.3 Points To</title>
<style>
#container {
    width:500px;
}
#mapCanvas {
    width:500px;
    height:300px;
    border-style:solid;
    border-width:2px;
    margin: 22px 0;
}
#location {
    float:right;
    text-align:right;
}
#cityDistance tr:nth-child(odd) { background-color:#eee; }
#cityDistance tr:nth-child(even) { background-color:#fff; }

.numDistance {
    text-align:right;
}
</style>
<script src="http://maps.google.com/maps/api/js?sensor=false&libraries=geometry"></script>
<script>
// global reference variable
var map;

// success callback function for getCurrentPosition
function geoSuccess(position) {
// get our lat and lng coordinates
var myPosLat = position.coords.latitude;
var myPosLng = position.coords.longitude;

// display the coords and timestamp object fields
document.getElementById('myPosLat').innerHTML = myPosLat;
document.getElementById('myPosLng').innerHTML = myPosLng;

// create our latlng object
var myLatlng = new google.maps.LatLng(myPosLat, myPosLng);

// set our options for the map and create the map
var myOptions = {
zoom: 14,
center: myLatlng,
mapTypeId: google.maps.MapTypeId.ROADMAP
}
map = new google.maps.Map(document.getElementById('mapCanvas'), myOptions);

// reverse geocode the lat and lng
reverseGeoCode(myLatlng);

// calculate the distance to points of interest
calculateDistance(myLatlng);

// update our status
document.getElementById('geoStatus').innerHTML = 'Location Retrieved';
}
// function to reverse geocode given a lat / lng
function reverseGeoCode(geoLatLng) {
// create our object instances
var geocoder     = new google.maps.Geocoder();
var infowindow   = new google.maps.InfoWindow();

// perform our geocoding
geocoder.geocode({'latlng': geoLatLng}, function(results, status) {
  if (status == google.maps.GeocoderStatus.OK) {
    // check if we received an address
    if (results[0]) {
      // create marker on map
      var marker = new google.maps.Marker({
        position: geoLatLng,
        map: map
      });

      // set the content to the address and open the window
      infowindow.setContent(results[0].formatted_address);
      infowindow.open(map, marker);
    } else {
      alert("Geocoder failed due to: " + status);
    }
  }
});

// calculate distance function
function calculateDistance(disLatLng) {
  // set up variables and objects for distance
  var conEarth = 3963.19; // ave. miles circumference
  var gmapsSpherLib = google.maps.geometry.spherical;

  // points of interest
  var NYCLatLng = new google.maps.LatLng(40.7141667,-74.0063889);
  var LDNLatLng = new google.maps.LatLng(51.5001524,-0.1262362);
  var SFOlatLng = new google.maps.LatLng(37.615223,-122.389979);

  // distance calculations
  var milesFromNYC =
    gmapsSpherLib.computeDistanceBetween(disLatLng, NYCLatLng, conEarth).
    toFixed(2);
  var distFromNYC =
    gmapsSpherLib.computeDistanceBetween(disLatLng, NYCLatLng, conEarth).
    toFixed(2);
  var milesFromSFO =
    gmapsSpherLib.computeDistanceBetween(disLatLng, SFOlatLng, conEarth).
    toFixed(2);
  var distFromSFO =
    gmapsSpherLib.computeDistanceBetween(disLatLng, SFOlatLng, conEarth).
    toFixed(2);
}

// set display with values
document.getElementById('divDistFromLDN').innerHTML = distFromLDN + ' mi.';
document.getElementById('divDistFromNYC').innerHTML = distFromNYC + ' mi.';
document.getElementById('divDistFromSFO').innerHTML = distFromSFO + ' mi.';
}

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
}

// display the error to the user
document.getElementById('geoStatus').innerHTML = errMessage;
}

// function to initialize call for position
function setLocation() {
var divStatus = document.getElementById('geoStatus');

// check for geolocation support
if (navigator.geolocation) {

// oldest allowed is 1 minute and timeout as 30 sec.
var posOptions = {maximumAge:60000,
timeout:30000};

// make asynchronous getCurrentPosition call
navigator.geolocation.getCurrentPosition(geoSuccess, geoErrorHandler,
posOptions);
}

divStatus.innerHTML = 'Retrieving your location.';
} else {
  // geolocation not supported
  divStatus.innerHTML = 'Geolocation API Not Supported';
}
// Launch the location retrieval
window.addEventListener('load', setLocation, false);
</script>
</head>
<body>
<div id="container">
<div id="mapCanvas"></div>
<div id="location">
<table id="status">
<tr>
<td colspan="2"><div id="geoStatus"></div></td></tr>
<tr>
<td>Latitude:</td>
<td class="numDistance"><div id="myPosLat"></div></td></tr>
<tr>
<td>Longitude:</td>
<td class="numDistance"><div id="myPosLng"></div></td></tr>
</table>
<div id="distance">
<table id="cityDistance">
<tr>
<td>London:</td>
<td class="numDistance"><div id="divDistFromLDN"></div></td></tr>
<tr>
<td>New York:</td>
<td class="numDistance"><div id="divDistFromNYC"></div></td></tr>
<tr>
<td>San Francisco:</td>
<td class="numDistance"><div id="divDistFromSFO"></div></td></tr>
</table>
</div>
</div>
</body>
</html>
```

页面加载时，您使用 getCurrentPosition 方法检索纬度和经度坐标，但会传递一些关键选项。将创建一个名为 posOptions 的对象，然后将其传递给 getCurrentPosition。在 posOptions 中，您将最大期限选项设置为 60000（即一分钟），超时设置为 30 秒（30000）。这告诉 getCurrentPosition 仅在位置信息的期限少于一分钟时才从先前缓存的位置获取数据。超时限制了 getCurrentPosition 检索位置所允许的时间长度：

```
var posOptions = {maximumAge:60000, timeout:30000};
```

获取位置信息后，您将使用 Google 脚本中的便捷地理编码器对象进行逆地理编码以获取完整地址，然后计算到三个城市的距离。结果将类似于图 10.3。

如本示例所示，您可以通过在 getCurrentPosition 调用中设置 PositionOptions 对象来控制位置获取的行为。这些选项允许您更改精度和性能，将您的应用程序调整为用户所需的体验。到目前为止，本示例中已包含地图、逆地理编码甚至距离计算。您可能已经考虑过移动空间以及如何随用户位置的变化而更改呈现给用户的信息。好吧，Geolocation API 正好有您需要的功能，您将在下一个示例中看到。

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_279_0.png)

| | |
|---|---|
| 伦敦: 3258.43 英里 | 位置已获取 |
| 纽约: 207.81 英里 | 纬度: 42.776201 |
| 旧金山: 2692.59 英里 | 经度: -71.077279 |

图 10.3 从三个城市计算的距离
