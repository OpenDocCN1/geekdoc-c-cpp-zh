

### 清单 18-4（续）

```java
/**
 * add some command words, but allow for less strict matching
 */
public void addRelaxedAllOnUnderstoodListener(OnUnderstoodListener listener, String... words) {
    add(listener, MATCH_LEVEL_STRICT, words);
    add(listener, MATCH_LEVEL_STEM, words);
    add(listener, MATCH_LEVEL_PHONETIC, words);
    add(listener, MATCH_LEVEL_PHONETIC_LESS_STRICT, words);
}

/**
 * allow matching at different levels of confidence
 */
private void add(OnUnderstoodListener listener, int matchType,
        String... words) {
    WordMatcher matcher;
    switch (matchType) {
    case MATCH_LEVEL_STEM:
        matcher = new StemmedWordMatcher(words);
        break;
    case MATCH_LEVEL_PHONETIC:
        matcher = new SoundsLikeWordMatcher(words);
        break;
    case MATCH_LEVEL_PHONETIC_LESS_STRICT:
        matcher = new SoundsLikeThresholdWordMatcher(3, words);
        break;
    case MATCH_LEVEL_STRICT:
    default:
        matcher = new WordMatcher(words);
        break;
    }
    add(new MatcherCommand(matcher, listener));
}
```
代码片段 VoiceAlertDialog.java

### 清单 18-5：实现 VoiceAlertDialog 所需的辅助类和接口

```java
public class MatcherCommand implements VoiceActionCommand
{
    private WordMatcher matcher;

    private OnUnderstoodListener onUnderstood;

    public MatcherCommand(WordMatcher matcher,
            OnUnderstoodListener onUnderstood)
    {
        this.matcher = matcher;
        this.onUnderstood = onUnderstood;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidence)
    {
        boolean understood = false;
        if (matcher.isIn(heard.getWords()))
        {
            understood = true;
            if (onUnderstood != null)
                onUnderstood.understood();
        }
        return understood;
    }

    public OnUnderstoodListener getOnUnderstood()
    {
        return onUnderstood;
    }

    public interface OnUnderstoodListener
    {
        public void understood();
    }
}
```

VoiceAlertDialog 类是实现多个语音操作的便捷方式。您可以使用它或之前描述的 MultiCommandVoiceAction 类来构建单轮对话。下一节将讨论将语音操作组合在一起以生成多轮对话。

## 实现多轮语音操作

某些语音操作需要多轮交互。例如，语音操作可能需要第二轮来允许用户在继续之前进行确认。除了请求确认之外，某些语音操作还需要多轮交互，以便用户输入所需的所有信息。

本节将探讨如何为食物对话的“编辑食物”语音操作实现此类多轮语音操作。在对话的第一轮中，用户激活 AddFood 或 RemoveFood VoiceActionCommands 并指定每个命令所需的部分输入。然后 VoiceActionCommands 通过执行 VoiceAction 启动第二轮，以收集剩余所需的输入。

### 实现多轮 AddFood

添加食物需要两个信息：名称和卡路里数量。用户使用两轮来一次指定一条信息。AddFood（如清单 18-6 所示）实现了第一轮。

### 清单 18-6：匹配添加命令词，然后启动新一轮以询问卡路里数量。

```java
public class AddFood implements VoiceActionCommand
{
    private static final String TAG = "AddFood";

    private WordMatcher match;
    private VoiceActionExecutor executor;

    private FtsIndexedFoodDatabase foodFts;
    private Context context;

    public AddFood(Context context, VoiceActionExecutor executor,
            FtsIndexedFoodDatabase foodFts, boolean relaxed)
    {
        String[] commandWords =
                context.getResources().getStringArray(R.array.food_add_command);
        Log.d(TAG, "add words: " + Arrays.toString(commandWords));

        if (relaxed)
        {
            // match "add" if 3 of the 4 soundex characters match
            // allows it to match add (code: A300) with bad (code: B300)
            match = new SoundsLikeThresholdWordMatcher(3, commandWords);
        }
        else
        {
            // match only if the use says "add" exactly
            match = new WordMatcher(commandWords);
        }

        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidenceScores)
    {
        boolean understood = false;

        //match first part: "add"
        int matchIndex = match.isInAt(heard.getWords());
        if (matchIndex >= 0)
        {
            //match second part: the food name
            String freeText = heard.getStringAfter(matchIndex);
            if (freeText.length() > 0)
            {
                String foodToAdd = freeText;

                // first command
                VoiceActionCommand askForCalories =
                new AskForCalories(context, executor, foodFts,
                foodToAdd);
                String calPromptFormat =
                context.getString(R.string.food_add_calories_prompt);
                String calPrompt = String.format(calPromptFormat, foodToAdd);
                // second command
                CancelCommand cancel = new CancelCommand(context, executor);
                // match either command, cancel first
                MultiCommandVoiceAction responseAction =
                new MultiCommandVoiceAction(Arrays.asList(cancel,
                askForCalories));
                // speak and display the same prompt when executing
                responseAction.setPrompt(calPrompt);
                responseAction.setSpokenPrompt(calPrompt);
                // retry if did not understand
                responseAction.setNotUnderstood(new WhyNotUnderstoodListener(
                context, executor, true));
                understood = true;
                executor.execute(responseAction);
            }
        }
        return understood;
    }
}
```
代码片段 AddFood.java

第一轮涉及用户通过说“add”激活命令，并通过说出食物名称来指定所需信息的一部分。如果 AddFood 的 interpret() 方法找不到其中任何一项，它将返回 false 并失败。否则，它将启动第二轮，使用包含两个 VoiceActionCommands 的 MultiCommandVoiceAction。一个是 CancelCommand，用于允许用户停止当前轮次；另一个是 AskForCalories，用于查询用户卡路里数量。

此 VoiceAction 具有两个有助于改善可用性的功能。首先，它会朗读提示：“<食物名称> 有多少卡路里？” 提示完成两件事：它让用户知道下一步说什么，并且它隐含地确认应用程序了解用户想要添加哪种食物。

其次，如果用户不认识卡路里提示中使用的食物名称，他们可以取消，因为他们知道语音识别失败了。

清单 18-7 显示了 AskForCalories 的代码。AskForCalories 匹配识别结果中的任何数字，完成将食物添加到数据库，并在完成时朗读提示以通知用户。

### 清单 18-7：匹配卡路里数量并添加新食物

```java
public class AskForCalories implements VoiceActionCommand
{
    private String foodToAdd;
    private FtsIndexedFoodDatabase foodFts;
    private VoiceActionExecutor executor;
    private Context context;

    public AskForCalories(Context context, VoiceActionExecutor executor,
            FtsIndexedFoodDatabase foodFts, String foodToAdd)
    {
        this.context = context;
        this.executor = executor;
        this.foodFts = foodFts;
        this.foodToAdd = foodToAdd;
    }

    @Override
    public boolean interpret(WordList heard, float[] confidenceScores)
    {
        boolean understood = false;
        // look for a number within "heard"
        for (String word : heard.getWords())
        {
            if (isNumber(word))
            {
                String responseFormat =
                        context.getResources().getString(
                                R.string.food_add_result);

                String response =
                        String.format(responseFormat, foodToAdd, word);

                // insert food
                foodFts.insertFood(foodToAdd, Float.parseFloat(word));
                executor.speak(response);
                understood = true;
            }
        }
        return understood;
    }

    private boolean isNumber(String word)
    {
        boolean isNumber = false;
        try
        {
            Integer.parseInt(word);
            isNumber = true;
        }
        catch (NumberFormatException e)
        {
            isNumber = false;
        }
        return isNumber;
    }
}
```

