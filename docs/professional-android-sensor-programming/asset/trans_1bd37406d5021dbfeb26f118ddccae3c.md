
### 清单 9-11（续）

```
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

Log.d(TAG, "Web Service Response -> " + response);

JSONObject json = new JSONObject(response);

String observation =
json.getJSONObject("weatherObservation")
.getString("observation");

// Split on whitespace
String[] values = observation.split("\\s+");

// Iterate of METAR string until SLP string is found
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
}

// Decode SLP string into numerical representation
StringBuffer sb = new StringBuffer(slpString);
sb.insert(sb.length() - 1, ". ");

float val1 = Float.parseFloat("10" + sb);
float val2 = Float.parseFloat("09" + sb);

mslp =
        (Math.abs((1000 - val1)) < Math.abs((1000 - val2))) ?
                val1 :
                val2;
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
            && (lastErrorMessageTimestamp == -1
            || ((uptime - lastErrorMessageTimestamp) > 30000)))
    {
        Toast.makeText(DetermineAltitudeActivity.this,
                R.string.webServiceConnectionFailureMessage,
                Toast.LENGTH_LONG).show();
    }

    lastErrorMessageTimestamp = uptime;
    else
    {
        DetermineAltitudeActivity.this.mslp = result;
    }

    DetermineAltitudeActivity.this.webServiceFetching = false;
}
```

# 摘要

本章扩展了第 5 章中关于气压计的信息，并提供了利用压力数据计算高度的实现。这只是气压计的一个用途，但很可能会成为压力数据最常见的用例之一。

使用基于气压计的高度数据可以为位置数据增加另一个维度，因为它允许设备在不使用 GPS 的情况下提供更精细的位置信息。

本章展示的应用程序足够健壮，使用户可以立即开始尝试使用气压计，前提是他们拥有带有该传感器的设备。借助传感器 API、标准大气压常量和 SensorManager.getAltitude() 方法，使用气压计数据相当简单。

下一章将介绍 Android 开放配件开发套件 (AOA)。AOA 允许外部硬件通过 USB 与 Android 设备通信。

# 10

# Android 开放配件

## 本章内容

- 介绍 AOA
- 解释 AOA 的工作原理以及开发者为何可能希望使用它
- 介绍 AOA 的一些局限性
- 提供使用 AOA 的代码示例

Android 开放配件 (AOA) 是一种协议，允许 Android 设备通过 USB 与外部传感器和执行器交互。这一对 Android SDK 的补充对电子爱好者和移动专业人士都很令人兴奋，因为它打开了对现实世界输入（如温度变化）做出反应以及控制现实世界对象（如灯光）的可能性，而不受移动电话当前外形规格或其当前硬件传感器的限制。

## AOA 简史

AOA 是 Android SDK 中一个相对较新且未被充分利用的功能，仅由 Google 在 2011 年 5 月的 Google I/O 开发者大会上宣布。Android SDK 对外部硬件（如 USB 设备，以及在某种程度上 NFC）的官方支持仍处于早期阶段，API 的初级状态可能有助于解释为什么会存在一些特性（例如电源要求，将在后面章节中描述）。

在宣布 Android SDK 中的 AOA API 同时，Google 还宣布了基于流行 Arduino 硬件平台的 Android 开发套件 (ADK) 微控制器可用。结合外部硬件，不难看出移动电话如何从仅仅是蜂窝功能手机转变为“口袋里的小型计算机”，这些计算机可以作为从可穿戴计算到家庭自动化等各种应用程序的“大脑”。

目前，AOA 项目大多仍停留在爱好者领域，但随着 AOA 平台的成熟和开源硬件运动的发展，我们应该开始看到更多基于此协议构建的商业项目，这很像 Apple 的 MFi（Made for iPhone/iPad/iPod Touch）计划，该计划允许第三方开发者创建 30 针 dock 接口配件。而且，与 Apple 的 MFi 计划不同，AOA 免费使用，没有许可费，也无需签署保密协议。根据我们的经验，似乎 AOA 开发存在两个主要障碍：缺乏支持 AOA 的 Android 设备和缺乏具有电子经验的 Android 开发者；希望本章能帮助解决后一个问题！

## USB 主机与 USB 配件

如果没有 AOA，由于 USB 协议的性质，大多数 Android 设备的 USB 端口无法充当 USB 主机，因此无法向外部配件发送命令。AOA 采用了一种巧妙的变通方法：Android 设备进入一种特殊的配件模式，在该模式下，虽然它从技术上讲充当外部硬件的配件，但它向外部硬件发送信息，硬件将其解释为命令。与此同时，外部硬件可以向 Android 设备发送传感器信息。

在实际物理配置中，外部硬件是 USB 主机（它为总线供电并枚举连接的设备），而 Android 设备是 USB 配件。但是，为了避免混淆，本书将外部硬件称为配件，将 Android 设备称为设备，尽管主从角色基本上是颠倒的。

## 电源要求

配件必须以 5V 提供 500mA 的充电电源给 Android 设备。虽然像温度传感器这样的小型外部设备在连接时需要为 Android 智能手机或平板电脑充电似乎很奇怪，但这只是底层 USB 协议的局限性，而非 AOA 开发人员的疏忽。AOA 的这一部分几乎肯定会在未来发生变化，因为会开发出协议变通方法，或者会有更多设备原生支持充当 USB 主机。

## 支持的 Android 设备

尽管大多数未来的 Android 设备将支持 AOA，但即使 Android 硬件拥有足够的操作系统版本，也不需要支持配件模式。尽管 AOA 最初随 Android 3.1 针对平板电脑发布，并回移植到手机的 2.3.4 版本，但是否将 AOA 包含在操作系统中的决定由设备制造商做出。许多由 CyanogenMod 等流行固件分发商构建的自定义 Android ROM 不支持 AOA（尽管某些版本的 CyanogenMod 支持它）。

要确保 AOA 支持，建议使用运行 2.3.4、3.1、4.0 及更高版本的 Google Nexus 系列手机。如果您使用的是非 Nexus 手机或 Android 平板电脑，一种快速检查兼容性的方法是在...中搜索 Microchip Technology, Inc. 的 Basic Accessory Demo 应用。在
