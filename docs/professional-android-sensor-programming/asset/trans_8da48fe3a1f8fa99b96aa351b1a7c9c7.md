

VoiceAction 类似于 GUI 对话框，VoiceActionCommand 类似于 GUI 对话框中的按钮。VoiceActionExecutor 为 VoiceActions 提供了相当于对话框 show() 方法的方法。清单 18-1 显示了 VoiceAction 和 VoiceActionCommand 接口，清单 18-2 显示了 VoiceActionExecutor 的实现。

实现 VUI 需要所有这些组件。例如，实现“食物编辑”语音操作涉及配置 VoiceAction 并使用 VoiceActionExecutor 执行。配置的 VoiceAction 为用户可能说出的每个可能命令（添加食物、移除食物或取消）使用一个 VoiceActionCommand 实现。如果三个 VoiceActionCommand 中的任何一个与识别结果匹配，它们将采取适当操作。接下来，本节描述 VoiceActionExecutor 实现。本章后续章节将探讨如何实现 VoiceAction 和 VoiceActionCommands。

VoiceActionExecutor 使用多种方法控制单个活动 VoiceAction 的语音识别和语音合成执行。要使 VoiceActionExecutor 工作，使用它的代码必须将其 receiveWhatWasHeard() 的结果传递给它。execute() 和 reExecute() 方法允许应用启动和重新启动 VoiceActions。如果 VoiceActionCommand 需要说出某些内容，它可以方便地调用 speak()。在说话提示时，VoiceActionExecutor 确保应用不会同时监听和说话。为实现此功能，它将 EXECUTE_AFTER_SPEAK 作为 utteranceId 传递给其 TTS，使用以下代码：

```
tts.speak(voiceAction.getSpokenPrompt(), TextToSpeech.QUEUE_ADD, null,
TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
```

TTS 在说完话后会调用 onDone() 方法，VoiceActionExecutor 将其转发到 onDoneSpeaking()。当 onDoneSpeaking() 接收到等于 EXECUTE_AFTER_SPEAK 的 utteranceId 时，它可以重新启动语音识别，因为它知道应用已完成语音提示的播放。

## 清单 18-1：VoiceAction 和 VoiceActionCommand 的接口

```
public interface VoiceAction
{
/**
* match String in heard, optionally take action and
* call OnNotUnderstoodListener if cannot match.
* @param heard recognition results
* @param confidenceScores score for each String in heard
* /
Boolean interpret(List<String> heard, float[] confidenceScores);
/**
* return the text to show as a prompt when executing <br>
* if there is no prompt, then return null or an empty string
* /
public String getPrompt();
public void setPrompt(String prompt);
/**
* the prompt to speak before presenting the recognition dialog
* /
public String getSpokenPrompt();

public void setSpokenPrompt(String prompt);
public boolean hasSpokenPrompt();

/**
 * to call when interpret cannot understand
 */
public void setNotUnderstood(OnNotUnderstoodListener notUnderstood);
public OnNotUnderstoodListener getNotUnderstood();

/**
 * ignore any responses below this minimum confidence
 */
public float getMinConfidenceRequired();

/**
 * confidence greater than this means
 * {@link OnNotUnderstoodListener#REASON_NOT_A_COMMAND}
 */
public float getNotACommandConfidenceThreshold();
public void setNotACommandConfidenceThreshold(
        float notACommandConfidenceThreshold);

/**
 * confidence less than this means
 * {@link OnNotUnderstoodListener#REASON_INACCURATE_RECOGNITION}
 */
public float getInaccurateConfidenceThreshold();
public void setInaccurateConfidenceThreshold(
        float inaccurateConfidenceThreshold);
}
public interface VoiceActionCommand
{
    boolean interpret(WordList heard, float[] confidenceScores);
}
```

## 清单 18-2：执行 VoiceActions

```
public class VoiceActionExecutor
{
    private static final String TAG = "VoiceActionExecutor";

    private VoiceAction active;
    private SpeechRecognizingActivity speech;

    /**
     * parameter for TTS to identify utterance
     */
    private final String EXECUTE_AFTER_SPEAK = "EXECUTE_AFTER_SPEAK";

    private TextToSpeech tts;

    public VoiceActionExecutor(SpeechRecognizingActivity speech)
{
    this.speech = speech;
    active = null;
}

/**
 * set the tts when it is ready to complete initialization
 */
public void setTts(TextToSpeech tts)
{
    this.tts = tts;
    if (Build.VERSION.SDK_INT >= 15)
    {
        tts.setOnUtteranceProgressListener(new UtteranceProgressListener()
        {
            @Override
            public void onDone(String utteranceId)
            {
                onDoneSpeaking(utteranceId);
            }

            @Override
            public void onError(String utteranceId)
            {
            }

            @Override
            public void onStart(String utteranceId)
            {
            }
        });
    }
    else
    {
        tts.setOnUtteranceCompletedListener(new OnUtteranceCompletedListener()
        {
            @Override
            public void onUtteranceCompleted(String utteranceId)
            {
                onDoneSpeaking(utteranceId);
            }
        });
    }
}

/**
 * external handleReceiveWhatWasHeard must call this
 */
public void handleReceiveWhatWasHeard(List<String> heard,
        float[] confidenceScores)
{
    active.interpret(heard, confidenceScores);
}

private void onDoneSpeaking(String utteranceId)
{
    if (utteranceId.equals(EXECUTE_AFTER_SPEAK))
    {
        doRecognitionOnActive();
    }
}

/**
 * convenient way to just reply with something spoken
 */
public void speak(String toSay)
{
    tts.speak(toSay, TextToSpeech.QUEUE_FLUSH,
                TextToSpeechUtils.EMPTY_PARAMS);
}

/**
 * execute the current active (@link VoiceAction) again speaking
 * extraPrompt before
 */
public void reExecute(String extraPrompt)
{
    if ((extraPrompt != null) && (extraPrompt.length() > 0))
    {
        tts.speak(extraPrompt, TextToSpeech.QUEUE_FLUSH,
                  TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
    }
    else
    {
        execute(getActive());
    }
}

/**
 * change the current voice action to this and then execute it, optionally
 * saying a prompt first
 */
public void execute(VoiceAction voiceAction)
{
    if (tts == null)
    {
        throw new RuntimeException("Text to speech not initialized");
    }

    setActive(voiceAction);

    if (voiceAction.hasSpokenPrompt())
    {
        tts.speak(voiceAction.getSpokenPrompt(), TextToSpeech.QUEUE_FLUSH,
                  TextToSpeechUtils.makeParamsWith(EXECUTE_AFTER_SPEAK));
    }
    else
LISTING 18-2 (continued)
{
    doRecognitionOnActive();
}

private void doRecognitionOnActive()
{
    Intent recognizerIntent =
        new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL,
        RecognizerIntent.LANGUAGE_MODEL_WEB_SEARCH);
    recognizerIntent.putExtra(RecognizerIntent.EXTRA_PROMPT, getActive()
        .getPrompt());
    speech.recognize(recognizerIntent);
}

private VoiceAction getActive()
{
    return active;
}

private void setActive(VoiceAction active)
{
    this.active = active;
}

code snippet VoiceActionExecutor.java
```

本节描述了如何使用 VoiceActions 和 VoiceActionCommands 定义 VUI。它还描述了 VoiceActionExecutor 及其如何执行 VoiceActions。既然你已经了解了如何运行 VoiceActions，接下来的两个部分将描述实现它们的方法。

## 执行 VoiceActionCommands

VoiceAction 负责匹配识别结果。如果无法匹配结果，它会回调到 OnNotUnderstoodListener（将在清单 18-12 中描述）。

可以使用 MultiCommandVoiceAction 实现 VoiceAction。清单 18-3 显示了其实现。该实现使用 AbstractVoiceAction，其中包含 VoiceAction 接口所需的简单 getter 和 setter 实现。MultiCommandVoiceAction 需要执行多个功能。

- 首先，MultiCommandVoiceAction 使用给定的 VoiceActionCommand 列表来匹配识别结果。它针对每个可能的识别结果遍历每个命令，直到有一个匹配。当多个 VoiceActionCommand 可以匹配特定语句时，VoiceAction 强制执行一项策略，即第一个匹配的命令生效。

- 其次，当没有 VoiceActionCommand 匹配时，MultiCommandVoiceAction 必须通过回调到 OnNotUnderstoodListener 来处理。本章后续章节将解释如何尽量减少这种情况发生的次数，以及在发生时如何处理。

