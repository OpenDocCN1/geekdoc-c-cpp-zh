
- 2. 创建一个新的公共 Quake 类。此类将用于存储每次地震的详细信息（日期、详情、位置、震级和链接）。重写 toString 方法以提供将在列表视图中表示每次地震的字符串。

```
package com.paad.earthquake;

import java.util.Date;
import java.text.SimpleDateFormat;
import android.location.Location;

public class Quake {
    private Date date;
    private String details;
    private Location location;
    private double magnitude;
    private String link;

    public Date getDate() { return date; }
    public String getDetails() { return details; }
    public Location getLocation() { return location; }
    public double getMagnitude() { return magnitude; }
    public String getLink() { return link; }

    public Quake(Date _d, String _det, Location _loc, double _mag, String _link) {
        date = _d;
        details = _det;
        location = _loc;
        magnitude = _mag;
        link = _link;
    }

    @Override
    public String toString() {
        SimpleDateFormat sdf = new SimpleDateFormat("HH.mm");
        String dateString = sdf.format(date);
        return dateString + " : " + magnitude + " " + details;
    }
}
```

- 3. 在 Earthquake Activity 中，重写 onCreate 方法以存储 Quake 对象的 ArrayList，并使用 ArrayAdapter 将其绑定到 ListView：

```
package com.paad.earthquake;

import java.io.IOException;
import java.io.InputStream;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.URL;
import java.net.URLConnection;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.Date;
import java.util.GregorianCalendar;
import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;
import android.app.Activity;
import android.app.Dialog;
import android.location.Location;
import android.os.Bundle;
import android.view.Menu;
import android.view.View;
import android.view.WindowManager;
import android.widget.ArrayAdapter;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.TextView;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.TextView;
import android.widget.AdapterView.OnItemClickListener;

public class Earthquake extends Activity {
    ListView earthquakeListView;
    ArrayAdapter<Quake> aa;

    ArrayList<Quake> earthquakes = new ArrayList<Quake>();

    @Override
    public void onCreate(Bundle icicle) {
        super.onCreate(icicle);
        setContentView(R.layout.main);
        earthquakeListView = (ListView)this.findViewById(R.id.earthquakeListView);
        int layoutID = android.R.layout.simple_list_item_1;
        aa = new ArrayAdapter<Quake>(this, layoutID , earthquakes);
        earthquakeListView.setAdapter(aa);
    }
}
```

- 4. 接下来，开始处理地震信息源。本示例中使用的信息源是 USGS 提供的震级大于 2.5 的一天地震信息源。

> 将信息源的位置作为外部字符串资源添加。这样您可以根据用户的位置潜在地指定不同的信息源。

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
 <string name="app_name">Earthquake</string>
 <string name="quake_feed">
 http://earthquake.usgs.gov/eqcenter/catalogs/1day-M2.5.xml
 </string>
</resources>
```

- 5. 在您的应用程序可以访问 Internet 之前，需要获得 Internet 访问权限。将 uses-permission 添加到清单中：

```
<uses-permission android:name="android.permission.INTERNET" />
```

- 6. 回到 Earthquake Activity，创建一个新的 refreshEarthquakes 方法，用于连接并解析地震信息源。提取每次地震并解析详细信息以获取日期、震级、链接和位置。在完成每次地震的解析后，将其传递给新的 addNewQuake 方法。

地震信息源 XML 在这里由 SAX 解析器解析。存在多种替代方案，包括 XmlPullParser。对替代 XML 解析技术（以及如何使用它们）的分析超出了本书的范围，但评估和比较您自己应用程序中可用的选项很重要。

```
private void refreshEarthquakes() {
    // Get the XML
    URL url;
    try {
        String quakeFeed = getString(R.string.quake_feed);
        url = new URL(quakeFeed);
    }

    URLConnection connection;
    connection = url.openConnection();

    HttpURLConnection httpConnection = (HttpURLConnection)connection;
    int responseCode = httpConnection.getResponseCode();

    if (responseCode == HttpURLConnection.HTTP_OK) {
        InputStream in = httpConnection.getInputStream();

        DocumentBuilderFactory dbf = DocumentBuilderFactory.newInstance();
        DocumentBuilder db = dbf.newDocumentBuilder();

        // Parse the earthquake feed.
        Document dom = db.parse(in);
        Element docEle = dom.getDocumentElement();

        // Clear the old earthquakes
        earthquakes.clear();

        // Get a list of each earthquake entry.
        NodeList nl = docEle.getElementsByTagName("entry");
        if (nl != null && nl.getLength() > 0) {
            for (int i = 0 ; i < nl.getLength(); i++) {
                Element entry = (Element)nl.item(i);
                Element title = (Element)entry.getElementsByTagName("title").item(0);
                Element g = (Element)entry.getElementsByTagName("georss:point").item(0);
                Element when = (Element)entry.getElementsByTagName("updated").item(0);
                Element link = (Element)entry.getElementsByTagName("link").item(0);
            }
        }
    }
}
String details = title.getFirstChild().getNodeValue();
String hostname = "http://earthquake.usgs.gov";
String linkString = hostname + link.getAttribute("href");

String point = g.getFirstChild().getNodeValue();
String dt = when.getFirstChild().getNodeValue();
SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd'T'hh:mm:ss'Z'");
Date qdate = new GregorianCalendar(0,0,0).getTime();
try {
  qdate = sdf.parse(dt);
} catch (ParseException e) {
  e.printStackTrace();
}

String[] location = point.split(" ");
Location l = new Location("dummyGPS");
l.setLatitude(Double.parseDouble(location[0]));
l.setLongitude(Double.parseDouble(location[1]));

String magnitudeString = details.split(" ")[1];
int end = magnitudeString.length()-1;
double magnitude = Double.parseDouble(magnitudeString.substring(0, end));
details = details.split(".*")[1].trim();

Quake quake = new Quake(qdate, details, l, magnitude, linkString);
// Process a newly found earthquake
addNewQuake(quake);
}
} catch (MalformedURLException e) {
  e.printStackTrace();
} catch (IOException e) {
  e.printStackTrace();
} catch (XmlPullParserException e) {
  e.printStackTrace();
} catch (SAXException e) {
  e.printStackTrace();
} finally {
}
```

```
private void addNewQuake(Quake _quake) {
// TODO: Add the earthquakes to the array list.
}
```

- 7. 更新 addNewQuake 方法，以便它将每个新处理的地震添加到 earthquake ArrayList 中。它还应通知 ArrayAdapter 底层数据已更改。

```
private void addNewQuake(Quake _quake) {
// TODO: Add the earthquakes to the array list.
// Add the new quake to our list of earthquakes.
earthquakes.add(_quake);

// Notify the array adapter of a change.
aa.notifyDataSetChanged();
}
```

- 8. 修改 onCreate 方法以在启动时调用 refreshEarthquakes：

```
@Override
public void onCreate(Bundle icicle) {
    super.onCreate(icicle);
    setContentView(R.layout.main);

    earthquakeListView = (ListView)this.findViewById(R.id.earthquakeListView);
    int layoutID = android.R.layout.simple_list_item_1;
    aa = new ArrayAdapter<Quake>(this, layoutID , earthquakes);
    earthquakeListView.setAdapter(aa);

    refreshEarthquakes();
}
```

> Internet 查找目前发生在主 UI 线程上。这是不良做法，因为如果查找时间超过几秒钟，应用程序将变得无响应。在第 9 章中，您将学习如何将此类昂贵或耗时的操作移动到 Service 和后台线程中。

- 9. 如果运行项目，您应该会看到一个 ListView，其中显示过去 24 小时内震级大于 2.5 的地震，如图 5-6 的屏幕截图所示。

- 10. 要使此应用程序更加有用，还需要两个步骤。首先，创建一个新菜单项，让用户按需刷新地震信息源。

- 10.1. 首先，为菜单选项添加一个新的外部字符串：

```
<string name="menu_update">
Refresh Earthquakes
</string>
```

- 10.2. 然后重写 Activity 的 onCreateOptionsMenu 和 onOptionsItemSelected 方法以显示和处理刷新地震菜单项：

![](img/5eb9f29342b60beb1c2227e9ed685767_214_0.png)
