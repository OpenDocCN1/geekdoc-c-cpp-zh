

用例 3 是让 Android 设备决定如何处理结果。很可能，它会决定启动网络搜索。

你的应用可以基于识别结果，使用 ACTION_WEB_SEARCH 操作而非 ACTION_RECOGNIZE_SPEECH 操作，指示 Android 发起其选择的操作。通常，识别器会携带识别出的语音将用户发送到网络浏览器。然而，Android 文档指出它可能会“触发另一种类型的操作”。你的应用可以通过包含 WEB_SEARCH_ONLY 额外项来禁用其他操作，并强制用户进入网络浏览器。

Android 确实会根据用户说的话触发其他操作。例如，如果用户说“e-mail programming is fun”，Android 会打开一个带有文本“programming is fun”的电子邮件提示。如果用户只说“programming is fun”，Android 会将“programming is fun”发送到网络浏览器。图 16-11 显示了这两种结果。

你可以在 ACTION_WEB_SEARCH 中使用一些其他额外项。如果你设置了 ORIGIN 字段，识别器会将该值作为引用 URL 包含在生成的 HTML 请求中。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_0.png)

图 16-10：显示在 PendingIntent 中发送的识别结果

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_1.png)

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_425_2.png)

图 16-11：执行 ACTION_WEB_SEARCH 时的两个结果，分别对应说出“e-mail programming is fun”（左）或“Programming is fun”（右）。

你还可以设置 PARTIAL_RESULTS 额外项，希望在用户说话时获得部分结果。然而，它可能在所有情况下都不起作用，因为正如 Android 文档所述：“服务器在某些或所有情况下可能会忽略对部分结果的请求。”根据我的经验，服务器经常会忽略。

总之，通过使用这三个用例，应用可以对识别结果的处理方式有一定控制。使用典型用例时，Activity 会发送 RecognizerIntent 并自行处理结果。然而，应用也可以通过指定一个 PendingIntent 并使用 ACTION_WEB_SEARCH 将结果转发给 Android。下一节将介绍一些帮助你实现这些用例的代码。

## 试试看

使用“试试语音”按钮调整各种参数，并观察 Android 识别你的语音的准确程度。以下是一些可以尝试的实验：

- 难以识别的短语：尝试选择“Cumin seeds”或“It’s not easy to wreck a nice beach”预设，然后尝试说出这些词。观察结果与你说的内容匹配的程度。
- 时序：尝试设置三个时序参数，查看它允许你暂停语音的时间以及语音录音持续的时间。
- 网络搜索：在设置中勾选“网络搜索”。然后说些什么。
- PendingIntent：勾选“结果的 Pending intent”。然后说些什么，并观察识别器如何启动另一个 Activity 来显示结果。

## 实现

执行语音识别需要大量样板代码。本节描述了你在两个类中需要的可复用代码。SpeechRecognizingActivity 和 SpeechRecognitionUtil 结合了本节描述的各个部分，以构建一个可复用库。另外，SayTheMagicWordDemo 演示了如何使用这些新类。

SpeechRecognitionUtil 包含常见的语音识别相关方法，例如初始化。SpeechRecognizingActivity 是一个抽象类，用于执行初始化、发送 RecognizerIntent，并从识别结果中提取数据。

使用这两个类的最简单方法是扩展 SpeechRecognizingActivity。如果你的应用可以这样做，几乎所有样板代码都将位于抽象类中。如果不能，你的应用可以将 SpeechRecognizingActivity 用作模板。

## 语音识别与语音合成 Activity

如果你的应用需要使用语音识别和 TTS，它可以扩展 SpeechRecognizingAndSpeakingActivity，该类扩展 SpeechRecognizingActivity 以包含 TTS。如果需要，它还会在初始化期间处理提示用户。本书的源代码包含这个方便的类供你使用。

清单 16-20 包含 SpeechRecognitionUtil 的一部分。除了其他便捷方法外，它还有两个用于初始化的方法。isSpeechAvailable() 确定设备是否支持语音。getLanguageDetails() 发送带有 ACTION_GET_LANGUAGE_DETAILS 操作的 Intent，并使用结果回调到 OnLanguageDetailsListener 实现。

## 清单 16-20：包含一些常见语音识别方法的实用类

```
public class SpeechRecognitionUtil
{
/**
* checks if the device supports speech recognition
* at all
*/
public static boolean isSpeechAvailable(Context context)
{
PackageManager pm = context.getPackageManager();
List<ResolveInfo> activities = pm.queryIntentActivities(
new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH), 0);
boolean available = true;
if (activities.size() == 0)
available = false;
return available;
}
/**
* collects language details and returns result to andThen
*/
public static void getLanguageDetails(Context context,
OnLanguageDetailsListener andThen)
{
Intent recognizerIntent = new Intent(
RecognizerIntent.ACTION_GET_LANGUAGE_DETAILS);
LanguageDetailsChecker checker = new LanguageDetailsChecker(andThen);
context.sendOrderedBroadcast(detailsIntent, null, checker, null,
Activity.RESULT_OK, null, null);
}
}
```

清单 16-21 包含抽象 SpeechRecognizingActivity 类。它有四个方法是扩展类必须实现的，用于处理初始化和接收识别结果时的各种回调。它还有两个方法是扩展类可以调用的。

在初始化期间，SpeechRecognizingActivity 在 onCreate() 中执行语音可用性检查。如果设备不支持语音识别，SpeechRecognizingActivity 会调用 speechNotAvailable()。如果扩展的 Activity 通过 checkForLanguage() 方法请求语言检查，SpeechRecognizingActivity 会带着结果调用 languageCheckResult()。

在执行期间，SpeechRecognizingActivity 提供一个 recognize() 方法来发送传入的 RecognizeIntent。使用 recognize() 可确保 onActivityResult() 能够正确处理识别结果。当 onActivityResult() 接收到识别结果时，它要么带着结果调用 receiveWhatWasHeard()，要么在出现识别问题时调用 recognitionFailure()。

SpeechRecognizingActivity 还提供了使用 SpeechRecognizer 而非 RecognitionIntent 进行直接语音识别的不同方法。下一节将描述如何使用这些方法。

## 清单 16-21：处理常见语音识别过程的抽象 Activity

```
public abstract class SpeechRecognizingActivity extends Activity implements RecognitionListener
{
    private static final String TAG = "SpeechRecognizingActivity";

    /**
     * code to identify return recognition results
     */
    public static final int VOICE_RECOGNITION_REQUEST_CODE = 1234;

    public static final int UNKNOWN_ERROR = -1;

    private SpeechRecognizer recognizer;

    // private VoiceAction active;

    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate(savedInstanceState);

        boolean recognizerIntent =
                SpeechRecognizer.isSpeechAvailable(this);
        if (!recognizerIntent)
        {
            speechNotAvailable();
        }
        boolean direct = SpeechRecognizer.isRecognitionAvailable(this);
        if (!direct)
        {
            directSpeechNotAvailable();
        }
    }
}
```

## 清单 16-21（续）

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
    SpeechRecognitionUtil.getLanguageDetails(this, andThen);
}
/**
 * execute the RecognizerIntent, then call
 * {@link #receiveWhatWasHeard(List, List)} when done
 */
public void recognize(Intent recognizerIntent)
{
    startActivityForResult(recognizerIntent,
            VOICE_RECOGNITION_REQUEST_CODE);
}
/**
 * Handle the results from the RecognizerIntent.
 */
@Override
protected void
onActivityResult(int requestCode, int resultCode, Intent data)
{
    if (requestCode == VOICE_RECOGNITION_REQUEST_CODE)
    {
        if (resultCode == RESULT_OK)
        {
            List<String> heard =
                    data.getStringArrayListExtra
                    (RecognizerIntent.EXTRA_RESULTS);
            float[] scores =
                    data.
                    getFloatArrayExtra
                    (RecognizerIntent.EXTRA_CONFIDENCE_SCORES);
        if (heard != null)
        {
            for (int i = 0; i < heard.size(); i++)
            {
                Log.d(TAG, i + ": " + heard.get(i));
            }
        }
        else
        {
            for (int i = 0; i < heard.size(); i++)
```

