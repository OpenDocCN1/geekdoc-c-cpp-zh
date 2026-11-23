

## 清单 16-14（续）

```
/**
 * @return the languagePreference
 */
public String getLanguagePreference()
{
    return languagePreference;
}

public String toString()
{
    StringBuilder sb = new StringBuilder();
    sb.append("Language Preference: ").append(getLanguagePreference())
        .append("\n");
    sb.append("Languages supported: ").append("\n");
    for (String lang : getSupportedLanguages())
    {
        sb.append(" * ").append(lang).append("\n");
    }
    return sb.toString();
}
}
```

清单 16-15 显示了 OnLanguageDetailsListener，它接收语言检查的结果。

## 清单 16-15：由 LanguageDetailsChecker 带语言数据调用

```
public interface OnLanguageDetailsListener
{
    public void onLanguageDetailsReceived(LanguageDetailsChecker data);
}
```

清单 16-16 显示了 SpeechRecognizingActivity.checkForLanguage() 方法，该方法用于检查语言支持。它执行以下操作：

- 定义 OnLanguageDetailsListener，它使用语言检查结果来判断设备是否支持某个区域设置。OnLanguageDetailsListener 将语言检查结果传递给抽象的 languageCheckResult() 方法。
- 创建 LanguageDetailsChecker 以接收语言检查结果并将其转发给 OnLanguageDetailsListener。
- 发送带有 RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS 操作的 Intent，以供 LanguageDetailsChecker 接收。

## 清单 16-16：为给定区域设置执行语言检查

```
protected void checkForLanguage(final Locale language)
{
    OnLanguageDetailsListener andThen = new OnLanguageDetailsListener()
{
    @Override
    public void onLanguageDetailsReceived(LanguageDetailsChecker data)
    {
        // do a best match
        String languageToUse = data.matchLanguage(language);
        languageCheckResult(languageToUse);
    }
};
Intent detailsIntent = new Intent();
    RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS);
    LanguageDetailsChecker checker = new LanguageDetailsChecker(andThen);
    sendOrderedBroadcast(detailsIntent, null, checker, null,
        Activity.RESULT_OK, null, null);
}
}
```

## 试试看

点击“试试语音”，然后选择“语言详情”菜单选项，以查看设备的输出。

该操作返回的“语言”并不完全符合任何标准。API 未指定这些“语言”字符串的格式。如图 16-8 所示，RecognizerIntent.GET_LANGUAGE_DETAILS 输出中的受支持语言格式混杂。它们倾向于遵循语言-国家格式，与 Locale.toString() 提供的非常相似，但并不完全相同。例如，语言列表包含 cmn-Hans-CN 和 Pig-latin 等字符串，这些字符串不符合任何标准。

这给你带来了一个问题。应用没有直接的方式来检查 Android 是否支持识别特定区域设置的语言。你的应用可以在 RecognizerIntent 中将 Locale.toString() 作为参数发送，以指定语言偏好。但是，如果你的应用向 Android 发送了它不支持的 Locale.toString()，识别器将只使用默认值。没有编程方式可以知道 Android 是使用默认值还是忽略了你的应用传入的 Locale.toString()。

幸运的是，Android 支持许多语言，因此 Google 很可能会支持你需要的语言。但是，它并不支持所有语言，例如冰岛语，其区域设置为 is_IS。在 Android 提供更多 API 之前，如果你的应用需要执行语言检查，则需要一些字符串匹配代码，例如清单 16-14 中的 matchLanguage() 方法。

## 试试看

在“试试语音”按钮中，使用“设置语言”菜单选项来测试不同的语言支持。你可以将语言更改为其他语言，例如 es-US。然后，你可以从预设列表中选择“Vamos a playa”并尝试说出该短语。此外，你可以使用“测试区域设置”菜单选项。它显示所有可用的区域设置，并将它们传递给 matchLanguage() 方法，以确定 Android 是否支持它们。

一旦应用检查了设备是否支持语音识别，并可选地检查了 Android 是否支持特定语言，它就可以使用语音识别了。下一节将描述如何通过发送 RecognizerIntent 来实现这一点。

## 使用 RecognizerIntent

要使用语音识别，应用必须创建并发送 RecognizerIntent。RecognizerIntent 类具有一组复杂的 extras 和操作，这些 extras 和操作仅在特定组合下有效。各种用途分为几个类别，涵盖三个可能的操作，每个操作都有其自身的 extras 用法。表 6-2 描述了 RecognizerIntent 中的三个可能操作。上一节介绍了 getLanguageDetails，本节将重点介绍其他两个操作。

## 表 16-3：RecognizerIntent 中使用的三种不同操作

| 操作 | 随同发送 | 描述 |
| :--- | :--- | :--- |
| RECOGNIZE_SPEECH | startActivityForResult() | 启动语音识别。 |
| WEB_SEARCH | startActivityForResult() | 启动语音识别，但允许 Android 对结果采取行动。通常，Android 决定执行网络搜索。 |
| GET_LANGUAGE_DETAILS | sendBroadcast() | 返回有关受支持和首选语言的一些信息。 |

要执行交互式语音识别并处理结果，应用可以使用 ACTION_RECOGNIZE_SPEECH。表 16-4 显示了相关的 extras。

## 表 16-4：ACTION_RECOGNIZE_SPEECH 的 extras

| 用途 | EXTRA |
| :--- | :--- |
| 如何收集 | PROMPT<br>SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS<br>SPEECH_INPUT_MINIMUM_LENGTH_MILLIS<br>SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS |
| 返回什么 | LANGUAGE_MODEL (必需)<br>LANGUAGE<br>MAX_RESULTS |
| 结果发送到哪里 | RESULTS_PENDINGINTENT<br>RESULTS_PENDINGINTENT_BUNDLE |
| 结果 | RESULTS<br>CONFIDENCE_SCORES |

要允许 Android 根据语音而不是应用采取行动，应用可以使用 ACTION_WEB_SEARCH。表 16-5 显示了相关的 extras。

## 表 16-5：ACTION_WEB_SEARCH 的 extras

| 用途 | EXTRA |
|---|---|
| 如何收集 | PROMPT<br>SPEECH_INPUT_COMPLETE_SILENCE_LENGTH_MILLIS<br>SPEECH_INPUT_MINIMUM_LENGTH_MILLIS<br>SPEECH_INPUT_POSSIBLY_COMPLETE_SILENCE_LENGTH_MILLIS |
| 返回什么 | LANGUAGE_MODEL (必需)<br>LANGUAGE<br>MAX_RESULTS<br>PARTIAL_RESULTS<br>ORIGIN |
| 结果发送到哪里 | WEB_SEARCH_ONLY |
| 结果 | RESULTS<br>CONFIDENCE_SCORES |

要执行语言详情检查（如前一节所述），应用可以使用 ACTION_GET_LANGUAGE_DETAILS。表 16-6 显示了相关的 extras。

## 表 16-6：ACTION_GET_LANGUAGE_DETAILS 的 extras

| 用途 | EXTRA |
|---|---|
| 如何收集 | (无) |
| 返回什么 | ONLY_RETURN_LANGUAGE_PREFERENCE |
| 结果发送到哪里 | (无) |
| 结果 | LANGUAGE_PREFERENCE<br>SUPPORTED_LANGUAGES |

表 16-4 和 16-5 中的“如何收集” extras 控制 Android 如何录制语音以及在执行此操作时向用户显示什么。“返回什么” extras 更改识别器返回的值。“结果发送到哪里” extras 确定谁接收结果。对于 ACTION_RECOGNIZE_SPEECH，extras 使开发者能够指定一个 PendingIntent 以接收识别结果。在 ACTION_WEB_SEARCH 中，应用可以选择强制 Android 将结果发送到网络浏览器。最后，应用使用“结果” extras 来提取数据，例如从 RecognizerIntent 返回的语音转文本内容。

## 语音录制过程

一旦应用发送 RecognizerIntent，Android 就会经历一个过程，显示对话框、录制音频并等待静音，以记录语音语句。如前所述，应用可以在 Intent 中使用 extras 来控制识别器执行此过程的某些方面。语音录制过程涉及以下步骤：

- 1. 应用发送 RecognizerIntent。
- 2. 用户等待最多几秒钟。
- 3. 语音提示对话框出现，带有可选提示。
- 4. 用户开始说话。
- 5. 应用录制，直到经过最短时间并且听到足够长的静音。
- 6. 语音提示对话框变为“工作中”，而应用与 Google 服务器通信。
- 7. 如果发生错误，设备会发出蜂鸣声、振动，并显示三个重试对话框中的一个。
- 8. Android 通过 onActivityResult() 将结果返回给应用。

影响语音录制的 extras 有几个类别：

- > 提示：调整用户在第一个提示中看到的词语。如图 16-9 所示，左侧的提示显示“Speak: My android and I went to the store.”。要设置提示，请设置以下 extra：
- > > PROMPT：要放入语音提示对话框中的文本。

- > 时序：识别器根据其听到的静音量和最小录制时间参数来确定何时停止录制。如图 16-9 所示，“工作中”提示显示了用户随时间录制的波形图片。中间的水平线在用户说话时是颠簸的，在静音时是平坦的。通常，应用不会更改时序参数。如果需要更改，应用可以设置以下 extras：
- > > MINIMUM_LENGTH：无论识别器听到多少静音，都控制其录制的最短时间。图 16-9 中的框 1 显示了最短时间。
- > > COMPLETE_SILENCE_LENGTH：识别器停止录制所需的静音量。如图 16-9 所示，在框 2 期间有静音，但不足以停止录制，直到框 3 期间。
- > > POSSIBLY_COMPLETE_SILENCE_LENGTH：识别器考虑停止录制所需的静音量。此 extra 的工作方式与 COMPLETE_SILENCE_LENGTH 类似。如果你的应用同时指定两个值，识别器将使用较小的值作为所需的静音量。

