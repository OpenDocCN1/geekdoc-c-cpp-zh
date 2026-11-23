

the air. 与在此重述该信息不同，以下部分侧重于从 Android 应用程序内发送和接收文本、数据和多媒体消息的实际操作。

## 在您的应用程序中使用 SMS 和 MMS

Android 通过 `SMSManager` 为您的应用程序提供完整的 SMS 功能。使用 SMS 管理器，您可以替换原生 SMS 应用程序来发送文本消息、响应传入的文本，或将 SMS 用作数据传输层。

目前，Android API 不包含从应用程序内创建 MMS 消息的简单支持，不过您可以在 Intent 中使用 `SEND` 和 `SEND_TO` 操作，通过设备上安装的消息应用程序发送 SMS 和 MMS 消息。

本章将演示如何同时使用 SMS 管理器和 Intent 从应用程序内发送消息。

SMS 消息传递并不完全可靠。与使用基于 IP 或 socket 的传输相比，使用 SMS 在应用程序之间传递数据消息速度慢、可能费用高昂，并且可能会出现高延迟。因此，SMS 并不真正适用于任何需要实时响应的场景。

尽管如此，SMS 网络的广泛采用和弹性使其成为向非 Android 用户交付内容以及减少对第三方服务器依赖的特别理想的工具。

## 使用 Intent 和原生客户端从您的应用程序发送 SMS 和 MMS

在许多情况下，您可能会发现将发送 SMS 和 MMS 消息的责任交给另一个应用程序，而不是在您的应用中实现一个完整的 SMS 客户端，会更容易。

为此，请使用带有 `Intent.ACTION_SENDTO` 操作的 Intent 调用 `startActivity`。将目标号码使用 `sms:` 架构表示法作为 Intent 数据指定。使用 `sms_body` 额外参数在 Intent 负载中包含要发送的消息，如清单 12-13 所示。

```
LISTING 12-13: Sending an SMS message using Intents

Intent smsIntent = new Intent(Intent.ACTION_SENDTO,
        Uri.parse("sms:55512345*"));
smsIntent.putExtra("sms_body", "Press send to me");
startActivity(smsIntent);
```

您还可以将文件（实际上是创建 MMS 消息）附加到您的消息中。添加带有要附加资源 URI 的 `Intent.EXTRA_STREAM`，并将 Intent `type` 设置为附加资源的 MIME 类型。

请注意，原生 MMS 应用程序不包含用于设置了 `type` 的 `ACTION_SENDTO` 的 Intent 接收器。相反，您需要使用 `ACTION_SEND`，并将目标电话号码作为地址额外参数包含在内，如清单 12-14 所示。

## 清单 12-14: 发送带有附加图像的 MMS 消息

```
// Get the URI of a piece of media to attach.
Uri attached_Uri = Uri.parse("content://media/external/images/media/1");

// Create a new MMS intent
Intent mmsIntent = new Intent(Intent.ACTION_SEND, attached_Uri);
mmsIntent.putExtra("sms_body", "Please see the attached image");
mmsIntent.putExtra("address", "07912355432");
mmsIntent.putExtra(Intent.EXTRA_STREAM, attached_Uri);
mmsIntent.setType("image/png");
startActivity(mmsIntent);
```

> 运行清单 12-14 中所示的 MMS 示例时，用户可能会被提示选择一个能够满足发送请求的应用程序，其中包括 Gmail、电子邮件和 SMS 应用程序。

## 手动发送 SMS 消息

Android 中的 SMS 消息传递由 SmsManager 处理。您可以使用静态方法 SmsManager.getDefault() 获取 SMS 管理器的引用，如以下代码片段所示。

```
SmsManager smsManager = SmsManager.getDefault();
```

> 在 Android 1.6（SDK 级别 4）之前，SmsManager 和 SmsMessage 类由 android.telephony.gsm 包提供。这些类现已弃用，SMS 类已移至 android.telephony，以确保对 GSM 和 CDMA 设备的通用支持。

要发送 SMS 消息，您的应用程序必须指定 SEND_SMS 使用权限。要请求此权限，请将其添加到清单中，如下所示：

```
<uses-permission android:name="android.permission.SEND_SMS"/>
```

## 发送文本消息

要发送文本消息，请使用 SMS 管理器中的 sendTextMessage，传入收件人的地址（电话号码）和要发送的文本消息，如清单 12-15 所示。

## 清单 12-15: 发送 SMS 消息

```
String sendTo = "5551234";
String myMessage = "Android supports programmatic SMS messaging!";
smsManager.sendTextMessage(sendTo, null, myMessage, null, null);
```

第二个参数可用于指定要使用的 SMS 服务中心；如果如清单 12-15 所示输入 null，则将为您的运营商使用默认服务中心。

最后两个参数允许您指定 Intent 来跟踪消息的传输和成功交付。

要响应这些 Intent，请创建并注册广播接收器，如下一节所示。

![](img/5eb9f29342b60beb1c2227e9ed685767_434_0.png)

## 跟踪和确认 SMS 消息传递

要跟踪发出的 SMS 消息的传输和交付成功情况，请实现并注册广播接收器，以侦听您在创建传递给 sendTextMessage 方法的 Pending Intent 时指定的操作。

第一个 Pending Intent 参数 sentIntent 在消息成功发送或发送失败时触发。接收此 Intent 的广播接收器的结果代码将是以下之一：

- `Activity.RESULT_OK` 表示传输成功
- `SmsManager.RESULT_ERROR_GENERIC_FAILURE` 表示非特定故障
- `SmsManager.RESULT_ERROR_RADIO_OFF` 当手机无线电处于关闭状态时
- `SmsManager.RESULT_ERROR_NULL_PDU` 表示 PDU（协议描述单元）故障

第二个 Pending Intent 参数 deliveryIntent 仅在目标收件人收到您的 SMS 消息后触发。

清单 12-16 显示了发送 SMS 并监控其传输和交付成功情况的典型模式。

```
String SENT_SMS_ACTION = "SENT_SMS_ACTION";
String DELIVERED_SMS_ACTION = "DELIVERED_SMS_ACTION";

// Create the sentIntent parameter
PendingIntent sentIntent = new Intent(SENT_SMS_ACTION);
PendingIntent sentPI = PendingIntent.getBroadcast(getApplicationContext(),
        0,
        sentIntent,
        0);

// Create the deliveryIntent parameter
Intent deliveryIntent = new Intent(DELIVERED_SMS_ACTION);
PendingIntent deliverPI =
        PendingIntent.getBroadcast(ApplicationContext(),
                0,
                deliveryIntent,
                0);

// Register the Broadcast Receivers
registerReceiver(new BroadcastReceiver() {
    @Override
    public void onReceive(Context _context, Intent _intent)
    {
        switch (getResultCode()) {
            case Activity.RESULT_OK:
                [ ... send success actions ... ]; break;
            case SmsManager.RESULT_ERROR_GENERIC_FAILURE:
                [ ... generic failure actions ... ]; break;
            case SmsManager.RESULT_ERROR_RADIO_OFF:
                [ ... radio off failure actions ... ]; break;
            case SmsManager.RESULT_ERROR_NULL_PDU:
                [ ... null PDU failure actions ... ]; break;
        }
    },
    new IntentFilter(SENT_SMS_ACTION));

registerReceiver(new BroadcastReceiver() {
    @Override
    public void onReceive(Context _context, Intent _intent)
    {
        [ ... SMS delivered actions ... ]
    },
    new IntentFilter(DELIVERED_SMS_ACTION));
}

// Send the message
smsManager.sendTextMessage(sendTo, null, myMessage, sentPI, deliverPI);
```

## 符合最大 SMS 消息大小

SMS 文本消息通常限制为 160 个字符，因此较长的消息需要分解为一系列较小的部分。SMS 管理器包含 divideMessage 方法，该方法接受字符串作为输入，并将其分解为消息的 ArrayList，其中每条消息的大小都小于最大允许大小。

然后，您可以使用 SMS 管理器上的 sendMultipartTextMessage 方法传输消息数组，如清单 12-17 所示。

