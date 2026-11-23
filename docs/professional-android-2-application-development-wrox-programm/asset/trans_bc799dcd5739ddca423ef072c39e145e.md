

```
// Normal menu options to let you set a group and ID
// values for the menu items you're adding.
int menuGroup = 0;
int menuItemId = 0;
int menuItemOrder = Menu.NONE;

// Provide the name of the component that's calling
// the action -- generally the current Activity.
ComponentName caller = getComponentName();

// Define intents that should be added first.
// Intent[] specificIntents = null;
// The menu items created from the previous Intents
// will populate this array.
MenuItem[] outSpecificItems = null;

// Set any optional flags.
int flags = Menu.FLAG_APPEND_TO_GROUP;

// Populate the menu
menu.addIntentOptions(menuGroup,
        menuItemId,
        menuItemOrder,
        caller,
        specificIntents,
        intent,
        flags,
        outSpecificItems);

return true;
}
```

## Linkify 简介

Linkify 是一个辅助类，它通过正则表达式模式匹配，在 TextView（及其派生类）中自动创建超链接。

与指定正则表达式模式匹配的文本将被转换为可点击的超链接，它会隐式触发 startActivity(new Intent(Intent.ACTION_VIEW, uri))，并将匹配的文本作为目标 URI。

您可以指定任何想要转换为链接的字符串模式；为方便起见，Linkify 类为常见内容类型（如电话号码和电子邮件/网页地址）提供了预设，如下一节所述。

## 原生 Linkify 链接类型

静态 Linkify.addLinks 方法接受要链接化的 View，以及 Linkify 类支持和提供的一个或多个默认内容类型的位掩码：WEB_URLS、EMAIL_ADDRESSES、PHONE_NUMBERS 和 ALL。

清单 5-12 展示了如何将 TextView 链接化以将网页和电子邮件地址显示为超链接。点击时，它们将分别打开浏览器和电子邮件应用程序。

### 清单 5-12：在代码中使用 Linkify

```
TextView textView = (TextView) findViewById(R.id.myTextView);
Linkify.addLinks(textView, Linkify.WEB_URLS|Linkify.EMAIL_ADDRESSES);
```

> 大多数 Android 设备至少有两个电子邮件应用程序：Gmail 和 Email。在多个 Activity 被解析为可能的操作消费者的情况下，系统会提示用户选择其偏好。

您还可以使用布局资源中的 android:autoLink 属性来链接化 View。它支持以下一个或多个（用 | 分隔）自描述值：none、web、email、phone 和 all。

### 清单 5-13：在 XML 中使用 Linkify

```
<TextView
android:layout_width="fill_parent"
android:layout_height="fill_parent"
android:text="@string/linkify_me"
autoLink="phone|email"
/>
```

## 创建自定义链接字符串

要定义自己的链接化字符串，您需要创建一个新的正则表达式模式来匹配您想要显示为超链接的文本。

与原生类型一样，您通过调用 Linkify.addLinks 来链接化目标 View，但这次传入新的正则表达式模式。您还可以传入一个前缀，当点击链接时，该前缀会被追加到目标 URI 之前。

清单 5-14 展示了一个 View 被链接化以支持由 Android 内容提供程序（您将在第 7 章中创建）提供的地震数据。链接化模式不包含完整的架构，而是匹配任何以 'quake' 开头并后跟数字的文本。然后在触发 Intent 之前，将内容架构追加到 URI 之前。

### 清单 5-14：在 Linkify 中创建自定义链接字符串

```
int flags = Pattern.CASE_INSENSITIVE;
Pattern p = Pattern.compile("\\bquake[0-9]+\\b", flags);
Linkify.addLinks(myTextView, p,
"content://com.paad.earthquake/earthquakes/");
```

Linkify 还支持 TransformFilter 和 MatchFilter 接口。这些接口提供了对目标 URI 结构和匹配字符串定义的额外控制，并按以下骨架代码所示使用：

```
Linkify.addLinks(myTextView, pattern, prefixWith,
 new MyMatchFilter(), new MyTransformFilter());
```

### 使用匹配过滤器

在您的匹配过滤器中实现 acceptMatch 方法，以向正则表达式模式匹配添加额外条件。当找到潜在匹配项时，将触发 acceptMatch，并将匹配的起始和结束索引（以及正在搜索的完整文本）作为参数传递。

![](img/5eb9f29342b60beb1c2227e9ed685767_190_0.png)

### 清单 5-15：使用 Linkify 匹配过滤器

```
class MyMatchFilter implements MatchFilter {
 public boolean acceptMatch(CharSequence s, int start, int end) {
 return (start == 0 || s.charAt(start-1) == '!');
 }
}
```

### 使用转换过滤器

转换过滤器允许您修改链接文本生成的隐式 URI，从而为您提供更多格式化文本字符串的自由。将链接文本与目标 URI 解耦，使您在向用户显示数据字符串时拥有更多自由。

要使用转换过滤器，请在您的转换过滤器中实现 transformUrl 方法。当 linkify 找到成功匹配时，它会调用 transformUrl，并传入使用的正则表达式模式和它创建的默认 URI 字符串。您可以修改匹配的字符串，并返回作为目标 URI，供其他 Android 应用程序“查看”。

清单 5-16 中所示的 TransformFilter 实现将匹配的文本转换为小写 URI。

![](img/5eb9f29342b60beb1c2227e9ed685767_190_1.png)

### 清单 5-16：使用 Linkify 转换过滤器

```
class MyTransformFilter implements TransformFilter {
 public String transformUrl(Matcher match, String url) {
 return url.toLowerCase();
 }
}
```

## 使用 Intents 广播事件

作为系统级消息传递机制，Intents 能够跨进程边界发送结构化消息。

迄今为止，您已经了解了如何使用 Intents 启动新的应用程序组件，但它们还可以通过 sendBroadcast 方法在组件之间匿名广播消息。您可以在应用程序中实现 Broadcast Receivers 来监听和响应这些广播 Intents。

广播 Intents 用于通知监听器系统或应用程序事件，扩展了应用程序之间的事件驱动编程模型。

广播 Intents 有助于使您的应用程序更加开放；通过使用 Intent 广播事件，您可以让自己和第三方开发人员对事件做出反应，而无需修改原始应用程序。在您的应用程序中，您可以监听广播 Intents 以替换或增强原生（或第三方）应用程序，或对系统更改和应用程序事件做出反应。

Android 广泛使用广播 Intents 来广播系统事件，例如电池充电电平、网络连接和来电。

### 使用 Intents 广播事件

广播 Intents 很简单。在您的应用程序中，构建要广播的 Intent 并使用 sendBroadcast 方法发送它。

设置 Intent 的操作、数据和类别，以便 Broadcast Receivers 能够准确确定其兴趣。在此场景中，Intent 操作字符串用于标识正在广播的事件，因此它应该是一个标识事件的唯一字符串。按照惯例，操作字符串的构建形式与 Java 包名称相同：

```
public static final String NEW_LIFEFORM_DETECTED =
    "com.paad.action.NEW_LIFEFORM";
```

如果您希望在 Intent 中包含数据，可以使用 Intent 的 data 属性指定 URI。您还可以包含 extras 来添加其他原始值。从事件驱动范式来看，extras 相当于传递给事件处理程序的可选参数。

清单 5-17 展示了使用先前定义的操作创建广播 Intent 的基本示例，并将其他事件信息作为 extras 存储。

```
Intent intent = new Intent(NEW_LIFEFORM_DETECTED);
intent.putExtra("lifeformName", lifeformType);
intent.putExtra("longitude", currentLongitude);
intent.putExtra("latitude", currentLatitude);
sendBroadcast(intent);
```

### 使用 Broadcast Receivers 监听广播

Broadcast Receivers 用于监听广播 Intents。要启用 Broadcast Receiver，需要将其注册，可以在代码中或在应用程序清单中注册。注册 Broadcast Receiver 时，必须使用 Intent Filter 来指定它正在监听哪些 Intents。

