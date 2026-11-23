

## 邻近提醒

### 本章内容

- 使用地理编码 API 将位置转换为纬度和经度点
- 使用 Android 邻近提醒
- 了解邻近提醒 API 的局限性
- 通过替代的邻近提醒实现获得更好的电池续航

前几章讨论了 Android 位置服务的基础知识：如何获取设备的当前位置以及如何跟踪移动中的设备。本章讨论位置服务的邻近提醒功能。邻近提醒呈现出一种略有不同的范式，即它们允许应用在设备进入或离开定义区域时收到通知，而不是在有新位置数据可用时通知应用。除了展示邻近提醒功能外，本章还介绍了与邻近提醒相关的一些局限性。

为了演示 Android 邻近提醒功能，本章提供了一个应用，允许用户为目标区域设置邻近提醒。一旦设备进入或离开目标区域，应用就会显示通知，提醒用户设备已进入或离开目标区域。

### 应用结构

示例应用必须执行三项主要任务，以实现当设备进入或离开用户定义区域时通知用户的总体目标。这些任务是：

- 允许用户以 LocationManager 可用于设置邻近提醒的方式定义目标位置
- 调用 LocationManager 以设置邻近提醒
- 响应邻近提醒以设置通知

为了完成第一项任务（即允许用户为邻近提醒定义目标区域），应用必须将用户输入的位置转换为 LocationManager 可用的形式。这里的复杂性在于，LocationManager 需要纬度和经度坐标来设置邻近提醒，而人类倾向于按名称引用位置。为了帮助弥补这一差距，Android 支持地理编码。

### 地理编码

地理编码是将位置名称转换为其纬度和经度坐标的行为。Android 原生提供地理编码和逆地理编码（将纬度和经度坐标转换为位置信息）的功能，无需第三方库。为了代表用户为某个位置设置邻近提醒，应用将允许用户搜索位置，然后对该位置进行地理编码，以获取邻近提醒所需的纬度和经度坐标。

示例应用包含 GeocodeActivity，该活动负责从用户处收集目标位置信息，并为 LocationManager 对位置进行地理编码。图 4-1 描绘了用于收集用户输入的 GeocodeActivity 类布局。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_81_0.png)

图 4-1：GeocodeActivity 屏幕

GeocodeActivity 的 UI 允许用户输入自由格式文本，并通过按“查找位置”按钮执行位置查询。随后，用户将根据其输入看到一系列可能的匹配项。从此处，用户可以为邻近提醒选择目标位置。图 4-1 显示了在用户输入位置字符串并按“查找位置”按钮后正在运行 GeocodeActivity 的应用。请注意，用户在输入位置时不需要非常具体。在此示例中，用户仅输入了 Springfield，应用呈现了一系列 Springfield 位置作为邻近提醒的候选目标位置。这一系列可能的位置匹配项是通过将用户提供的位置字符串传递给 Geocoder 类生成的。

### android.location.Geocoder

Geocoder 类负责 Android 中的地理编码和逆地理编码。在示例应用中，当用户单击“查找位置”按钮时，会调用 Geocoder。GeocodeActivity 的清单指定，单击按钮时将运行方法 onLookupLocationClick()。onLookupLocationClick() 的实现如清单 4-1 所示。

### 清单 4-1：使用 Geocoder

```
private static final int MAX_ADDRESSES = 30;
public void onLookupLocationClick(View view)
{
    if (Geocoder.isPresent())
    {
        EditText location =
        (EditText) findViewById(R.id.enterLocationValue);

        try
        {
            Geocoder geocoder = new Geocoder(this);
            List<Address> addressList =
            geocoder.getFromLocationName(location.getText().toString(),
            MAX_ADDRESSES);

            List<AddressWrapper> addressWrapperList =
            new ArrayList<AddressWrapper>();

            for (Address address : addressList)
            {
                addressWrapperList.add(new AddressWrapper(address));
            }

            ArrayAdapter<AddressWrapper> arrayAdapter =
            new ArrayAdapter<AddressWrapper>(this,
            android.R.layout.simple_list_item_single_choice,
            addressWrapperList);
            setListAdapter(arrayAdapter);
        }
        catch (IOException e)
        {
            Log.e(TAG, "Could not geocode address", e);

            new AlertDialog.Builder(this)
            .setMessage(R.string.geocodeErrorMessage)
            .setTitle(R.string.geocodeErrorTitle)
            .setPositiveButton(android.R.string.ok,
            new DialogInterface.OnClickListener()
            {
                @Override
                public void onClick(DialogInterface dialog, int which)
                {
                    dialog.dismiss();
                }
            }).show();
        }
    }
}
```

该方法首先调用 `Geocoder.isPresent()`，以确保执行地理编码和逆地理编码所需的方法（`Geocoder.getFromLocationName()` 和 `Geocoder.getFromLocation()`）在设备运行的 Android 版本中具有具体实现。`isPresent()` 方法仅在 API 级别 9 及更高版本中可用。需要注意的是，即使 `Geocoder.isPresent()` 返回 true，执行地理编码的方法仍可能返回空列表。虽然 `Geocoder.isPresent()` 方法提供了一些关于是否可以执行地理编码的指导，但它不提供任何保证。

在检查 `Geocoder.isPresent()` 的返回值后，将从 `EditText` 视图中读取用户输入的位置字符串，并连同要返回的最大位置数（`MAX_ADDRESSES`）一起传递给 `Geocoder.getFromLocationName()`。示例应用将 `Geocoder.getFromLocationName()` 限制为 30 个地址。此值应确保用户想要的位置包含在返回值中。

传递给 `Geocoder.getFromLocationName()` 的字符串参数不需要是正确的地址即可执行地理编码。如图 4-1 所示，用户可以输入松散定义的位置，例如城市名称。在此示例中，`Geocoder.getFromLocationName()` 将返回一系列可能的匹配项。自然，位置字符串越具体，返回的位置数量就越少。例如，包含门牌号、街道名称、城市、州和国家的常规街道地址将产生少量匹配项（很可能只有一个）。另一方面，简单的城市名称将产生大量匹配项，因为可能存在同名的多个城市。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_83_0.png)

图 4-2：地理编码自由女神像

`Geocoder.getFromLocationName()` 方法在可解析的查询字符串方面非常灵活。除了位置外，它还可以解析地标的坐标，如图 4-2 所示。

`Geocoder.getFromLocationName()` 依赖于网络查找来解析查询字符串的位置坐标。如果由于连接问题导致网络查找失败，`Geocoder.getFromLocationName()` 将抛出 `IOException`。在示例应用中，随后会显示一个 `AlertDialog` 以告知用户问题并建议他们重新提交查询。显示 `AlertDialog` 将提供一些关于调用失败频率的洞察。

### 读取地理编码响应

`Geocoder.getFromLocationName()` 的输出是一系列 `Address` 对象，表示作为参数传递的字符串的可能位置。`Address` 类包含关于位置的多个信息，包括特定于区域设置的地址表示以及位置的纬度和经度坐标。`Address` 中包含的数据基于

