

该方法首先读取 `event.values` 数组以获取原始气压计读数。`event.values` 是浮点数数组，对于气压计，传感器数据位于第一个（第零个）位置。

清单 9-6 对 `SensorManager.getAltitude()` 进行了两次调用。第一次调用使用 `SensorManager.PRESSURE_STANDARD_ATMOSPHERE` 常量，第二次调用将 `mslp` 变量作为第一个参数传递。回顾本章前面的内容，`SensorManager.getAltitude()` 的第一个参数是海平面高度。第一次调用使用标准压力常量，在计算相对高度时可得出相当准确的高度结果。

然而，如果需要更准确的高度数据，应使用平均海平面气压（MSLP）。如第 5 章所述，MSLP 是由气象站等外部来源报告的气压。虽然使用 MSLP 可以在计算高度时提供更高的精度，但必须先从该外部来源获取。幸运的是，互联网上的许多地方通过 Web 服务提供 MSLP 信息。

`DetermineAltitudeActivity` 利用此类 Web 服务之一，根据设备的当前位置获取 MSLP。设置该值后，可在 `onSensorChanged()` 中使用，以用 MSLP 计算的高度更新 UI。因为 Web 服务应异步访问（且不在主线程上），`onSensorChanged()` 在访问前需要验证 `mslp` 变量是否已设置。因此，在使用其值之前需要检查 `mslp` 是否为 null。

下一节将讨论如何获取 MSLP 值。

## 获取 MSLP 值

要使用 MSLP，`DetermineAltitudeActivity` 会连接到远程 Web 服务，并将设备的当前位置作为参数提供给 Web 服务调用。Web 服务会响应包含所发送位置的 MSLP 的天气数据。为了方便访问 Web 服务，`DetermineAltitudeActivity` 包含一个私有内部类 `MetarAsyncTask`，它在另一个线程中调用 Web 服务（以避免阻塞主线程，这可能导致“应用程序无响应”错误）并处理响应。清单 9-7 显示了 `MetarAsyncTask` 的实现。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_206_0.png)

## 清单 9-7：访问天气 Web 服务并获取 MSLP 数据的类

```java
private class MetarAsyncTask extends AsyncTask<Number, Void, Float>
{
    private static final String WS_URL =
            "http://ws.geonames.org/findNearByWeatherJSON";
    private static final String SLP_STRING = "slp";

    @Override
    protected Float doInBackground(Number... params)
    {
        Float mslp = null;
        HttpURLConnection urlConnection = null;
        try
        {
            // Generate URL with parameters for web service
            Uri uri =
                Uri.parse(WS_URL)
                .buildUpon()
                .appendQueryParameter("lat", String.valueOf(params[0]))
                .appendQueryParameter("lng", String.valueOf(params[1]))
                .build();
            // Connect to web service
            URL url = new URL(uri.toString());
            urlConnection = (HttpURLConnection) url.openConnection();
            // Read web service response and convert to a string
            InputStream inputStream =
                new BufferedInputStream(urlConnection.getInputStream());
            // Convert InputStream to String using a Scanner
            Scanner inputStreamScanner =
                new Scanner(inputStream).useDelimiter("\\A");
            String response = inputStreamScanner.next();
            inputStreamScanner.close();
            Log.d(TAG, "*Web Service Response -> * " + response);
            JSONObject json = new JSONObject(response);
            String observation =
                json
                .getJSONObject("weatherObservation")
                .getString("observation");
            // Split on whitespace
            String[] values = observation.split("\\s+");
            // Iterate over METAR string until SLP string is found
            String slpString = null;
            for (int i = 1; i < values.length; i++)
            {
                String value = values[i];
                if (value.startsWith(SLP_STRING.toLowerCase())
                    || value.startsWith(SLP_STRING.toUpperCase()))
                {
                    slpString =
                        value.substring(SLP_STRING.length());
                    break;
                }
            }
            // Decode SLP string into numerical representation
            StringBuffer sb = new StringBuffer(slpString);

            sb.insert(sb.length() - 1, '*');

            float val1 = Float.parseFloat("10" + sb);
            float val2 = Float.parseFloat("09" + sb);

            mslp =
                (Math.abs((1000 - val1)) < Math.abs((1000 - val2)))
                    ? val1
                    : val2;
        }
        catch (Exception e)
        {
            Log.e(TAG, "Could not communicate with web service", e);
        }
        finally
        {
            if (urlConnection != null)
            {
                urlConnection.disconnect();
            }
        }
        return mslp;
    }

    @Override
    protected void onPostExecute(Float result)
    {
        long uptime = SystemClock.uptimeMillis();

        if (result == null
            && (lastErrorMessage == -1
            || (uptime - lastErrorMessageTimestamp) > 30000))
        {
            Toast.makeText(DetermineAltitudeActivity.this,
                R.string.webServiceConnectionFailureMessage,
                Toast.LENGTH_LONG).show();

            lastErrorMessageTimestamp = uptime;
        }
        else
        {
            DetermineAltitudeActivity.this.mslp = result;
        }

        DetermineAltitudeActivity.this.webServiceFetching = false;
    }
}
```

本章示例中使用的 Web 服务由 www.geonames.org 提供。GeoNames 提供一个简单的 Web 服务（以及其他服务），它以坐标值（纬度和经度）作为参数并返回天气数据。GeoNames Web 服务可以返回 XML 和 JSON 格式的数据。在本示例中，Web 服务以 JSON 格式返回响应。有关 GeoNames 提供的其他服务的更多信息，请查看其网站。

GeoNames 天气 Web 服务以 METAR 字符串编码的形式返回天气数据。METAR 是一种常用于格式化天气数据的标准。它被飞行员和气象学家用于进行天气预测，并通过国际民航组织（ICAO）进行标准化。

包含天气数据的典型 METAR 字符串如下：

```
KNQU 021756Z 30004KT 10SM CLR 13/07 A3017 RMK AO2 SLP218 T01280072 10128 20500 58004
```

METAR 字符串由空格分隔，包含各种天气数据组件。第一个字符串（本例中为 KNQU）是数据来源报告站的唯一标识符。报告站之后是编码的天气数据。METAR 字符串的完整内容超出了本章的范围。目前只需知道，METAR 字符串中包含海平面气压的部分以 SLP 开头。对于前面的 METAR 字符串，编码的海平面气压为 SLP218。

尽管 METAR 是标准化的，但世界各地的不同地区确实会对标准进行特定于本地的补充。例如，前面 METAR 字符串中位于 SLP 的数据仅适用于北美，可能不存在于世界其他地区的 METAR 字符串中。

要从 GeoNames Web 服务接收 METAR 编码的天气数据，MetarAsyncTask 必须生成 HTTP 请求并将其发送到 Web 服务。它在 MetarAsyncTask.doInBackground() 的第一部分中使用以下代码执行此操作：

```java
// Generate URL with parameters for web service
Uri uri =
    Uri.parse(WS_URL)
    .buildUpon()
    .appendQueryParameter("lat", String.valueOf(params[0]))
    .appendQueryParameter("lng", String.valueOf(params[1]))
    .build();
```

```java
// Connect to web service
URL url = new URL(uri.toString());
urlConnection = (HttpURLConnection) url.openConnection();
```

```java
// Read web service response and convert to a string
InputStream inputStream =
    new BufferedInputStream(urlConnection.getInputStream());
```

```java
// Convert InputStream to String using a Scanner
Scanner inputStreamScanner =
    new Scanner(inputStream).useDelimiter("\\A");
String response = inputStreamScanner.next();
inputStreamScanner.close();
```

