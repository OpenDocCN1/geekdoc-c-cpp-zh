

在本节中，你将编写一个插件，将纯文本地址（例如“111 River Street Hoboken, NJ 07030”）转换为动态生成的交互式 Google 地图。

## 访问 Google 地理编码 API

将地址转换为地图的第一步是对此地址进行“地理编码”。地理编码定义为将标准地址（例如“108 Ocean Ave. Amityville, NY 11701”）转换为地理经纬度坐标（例如“40.6665060, -73.4147750”）的过程。这些坐标由 Google Maps API 用于在地图上定位特定位置，并根据指定的坐标在地图上绘制标记。

目前，Google 地理编码 API 可以以两种格式返回结果：JSON 或 XML。在本示例中，你将使用 JSON 格式，并运用第 9 章“HTTP API”中关于 HTTP 请求的技术。

Google 已使与其 API 交互的过程变得简单。要检索坐标，你可以请求以下 URL：http://maps.google.com/maps/api/geocode/$output?parameters，其中 $output 将是格式输出（例如“json”），而 $parameter 将是用于地理编码的附加参数查询字符串。

你只需向此 API 传递两个必需参数：address 或 latlng，以及 sensor：

- 由于你不知道纬度和经度坐标，因此使用 address 参数。该参数是你要地理编码的完整纯文本地址，采用 URL 编码形式。
- sensor 参数指示请求是否来自带有位置传感器的设备（例如智能手机）。将此变量设置为 false。

你可以通过在任何浏览器中加载地理编码 API URL 并填充所需参数来轻松测试此功能：http://maps.google.com/maps/api/geocode/json?address=1600+PennsylvaniaAve.+Washington,+DC&sensor=false。

如你所见，返回的 JSON 结果包含地址的经纬度坐标以及其他数据，例如邮政编码（我们在请求中未发送该数据）。

现在编写函数 `boj_gmap_geocode()` 来对地址进行地理编码：

```php
<?php

// Geocode an address: return array of latitude & longitude
function boj_gmap_geocode( $address ) {
    // Make Google Geocoding URL
    $map_url = 'http://maps.google.com/maps/api/geocode/json?address=';
    $map_url .= urlencode( $address ).'&sensor=false';

    // Send GET request
    $request = wp_remote_get( $map_url );

    // Get the JSON object
    $json = wp_remote_retrieve_body( $request );

    // Make sure the request was successful or return false
    if( empty( $json ) )
	return false;

    // Decode the JSON object
    $json = json_decode( $json );

    // Get coordinates
    $lat = $json->results[0]->geometry->location->lat; //latitude
    $long = $json->results[0]->geometry->location->lng; //longitude

    // Return array of latitude & longitude
    return compact( 'lat', 'long' );
}
?>
```

此函数向 Google 地图地理编码 API 发送请求，并接收 JSON 响应，解码后包含纬度和经度。对其进行测试以检查返回值格式：

```php
<?php
$coords = boj_gmap_geocode( '108 Ocean Ave. Amityville, NY' );
var_dump( $coords );

/* Result:
array(2) {
  ["lat"]=> float(40.666506)
  ["long"]=> float(-73.414775)
}
*/
?>
```

有关此函数中使用的函数的更多详细信息和说明，请参阅第 9 章。

### 存储 API 结果

短代码的一个重要方面是它们每次都会动态生成内容。但每次显示文章时都向 Google 地图地理位置 API 发出 HTTP 请求效率不高，因为这会减慢每次页面加载速度。

作为替代方案，当地址已被地理定位时，你可以将其坐标存储在附加到文章的元数据中。这样，下次显示同一篇文章时，纬度和经度将与其他所有文章元数据一起自动从数据库中获取，从而节省一次 HTTP 请求。

> 文章元数据（在 WordPress 编写界面中可作为“自定义文章字段”访问）与文章数据本身同时获取，因此读取其中存储的信息不会发出额外的 SQL 查询。有关文章元数据的更多信息，请参阅第 11 章“扩展文章”。

与使用函数 `boj_gmap_geocode()` 从 Google API 获取坐标不同，你可以使用代理函数 `boj_gmap_get_coords()`，它首先检查文章元数据中的信息。如果信息缺失，它将从 Google 重新获取，然后将其存储在元数据中以便以后更快地重复使用。

以下是你的代理函数：

```php
<?php

// Convert a plain text address into latitude & longitude coordinates
// Retrieved from meta data if possible, or get fresh then cached otherwise
function boj_gmap_get_coords( $address = '111 River Street Hoboken, NJ' ) {

    // Current post id
    global $id;

    // Check if we already have this coordinates in the database
    $saved = get_post_meta( $id, 'boj_gmap_addresses' );
    foreach( (array)$saved as $saved ) {
        if( isset( $saved['address'] ) && $saved['address'] == $address ) {
            extract( $saved );
            return compact( 'lat', 'long' );
        }
    }

    // Coordinates not cached: let's fetch them from Google
    $coords = boj_gmap_geocode( $address );
    if( !$coords ) {
        return false;
    }

    // Cache result in a post meta data
    add_post_meta( $id, 'boj_gmap_addresses', array(
        'address' => $address,
        'lat' => $coords['lat'],
        'long' => $coords['long']
    ) );

    extract( $coords );
    return compact( 'lat', 'long' );
}
?>
```

每次首次对地址进行地理定位时，`add_post_meta()` 调用会将类似于以下内容的数组插入到名为 'boj_gmap_addresses' 的文章元数据中：

```php
array(
    'address' => '108 Ocean Ave. Amityville, NY',
    'lat' => 40.666506,
    'long' => -73.414775
)
```

在下次页面加载时，应从文章元数据中找到并检索坐标。

## 访问 Google 地图 API

现在你知道如何使用 Google 地理编码 API 将地址转换为经纬度坐标，你可以使用 Google 地图 API 将这些坐标绘制到 Google 地图上。

### API 概念

交互式 Google 地图是使用 JavaScript 创建的，必须将其插入到要显示地图的页面中。在将其直接集成到插件之前，你将学习如何在 HTML 页面中嵌入此类地图：

首先，你需要插入主脚本：

```html
<script type="text/javascript"
src="http://maps.google.com/maps/api/js?sensor=false">
```

然后，插入特定于地图的 JavaScript 部分，将其封装在其自身的函数中：

```javascript
function initialize_map() {
```

一个对象持有带有特定纬度和经度参数的 Google 地图新实例：

```javascript
var myLatlng = new google.maps.LatLng(45.124099, -123.113634);
```

另一个对象可以定义地图选项：其缩放级别、中心位置以及地图类型（地形、道路、卫星或混合）：

```javascript
var myOptions = {
    zoom: 4,
    center: myLatlng,
    mapTypeId: google.maps.MapTypeId.SATELLITE
}
```

现在，你将地图附加到 HTML 对象（例如 <div>）：这里带有属性 id "map_canvas"：

```javascript
var map = new google.maps.Map( document.getElementById("map_canvas"), myOptions );
```

以下字符串保存自定义文本，该文本在点击地图上的标记时显示的信息窗口中显示：

```javascript
var contentString = '<div id="content">'+'
    '<p><b>Firefox Crop Circle</b>: Somewhere in a field in Oregon'+'
    ', this 67 metre wide icon was created by the Oregon State University'+'
    'Linux Users Group to celebrate the launch of Firefox version 2</p>'+'
    '</div>';
```

此字符串现在附加到 InfoWindow 对象的新实例：

```javascript
var infowindow = new google.maps.InfoWindow({
    content: contentString
});
```

