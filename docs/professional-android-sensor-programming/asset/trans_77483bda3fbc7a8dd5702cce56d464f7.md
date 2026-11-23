

```
removed = toRemove;
        }
    }
    return removed;
}
```

清单 17-15 展示了“比较”的一个实现。它执行 `PtsIndexedFoodDatabase` 然后选择前两个匹配项。它假设食物名称不容易互相混淆，并且通常没有重叠单词。

### 清单 17-15：比较匹配

```
public String compareCalories(String toMatch)
{
    String comparison = null;
    PtsIndexedFoodDatabase food = PtsIndexedFoodDatabase.getInstance(null);
    //do or match
    List<MatchedFood> match = food.retrieveBestMatch(toMatch, false, true, false);
    if (match.size() > 1)
    {
        Food firstMatch = match.get(0).getFood();
        Food secondMatch = match.get(1).getFood();
        Log.d(TAG, "matched compare: " + firstMatch + " * with * " + secondMatch);
        comparison = makeComparisonResultString(firstMatch, secondMatch);
    }
    return comparison;
}
```

最后，清单 17-16 显示了“添加”的代码。首先，代码使用 `WordMatcher` 匹配“添加”；如果匹配，代码将第一个字符串之后的所有文本作为自由文本。然后它使用自由文本作为要添加的食物名称。代码假设“添加”始终是用户语句中的第一个单词。

### 清单 17-16：添加匹配

```
public Food addFreeText(String toMatch)
{
    Food toAdd = null;
    WordMatcher dc = new WordMatcher("add");
    String [] tokens = toMatch.split("\\s");
    if (dc.isIn(tokens) && tokens.length > 1)
    {
        //after the first space
        String freeText = toMatch.substring(toMatch.indexOf(" ") + 1);
        Log.d(TAG, "matched add " + freeText);
        toAdd = new Food(freeText);
    }
    return toAdd;
}
```

虽然这些实现所做的假设可能使它们看起来不够理想，但它们在真实语音输入上表现稳健。这些实现具有单词识别的优势，即能抵抗插入的单词以及单词出现的顺序。这些优势可能意味着用户输入更加容易。

## 考虑顺序

上一节展示了不需要应用程序考虑顺序的多部分命令的实现。该方法忽略了冲突的可能性，并做出了可能导致某些识别失败的假设。本节探讨了几种考虑顺序的方法。这些方法需要一些处理，并对用户输入施加更多约束。

考虑顺序来匹配多部分命令要求您的应用程序引入一个新对象 WordList。WordList 的源代码在清单 17-17 中。WordList 将字符串拆分为标记，然后 `getStringAfter()` 允许匹配方法检索源字符串中某个索引之后的字符串。`getStringWithout()` 允许代码检索不包含某些单词的字符串版本。

### 清单 17-17：按位置提取语句部分

```
public class WordList
{
    private String [] words;

    private String source;

    public WordList(String source)
    {
        this.source = source;
        words = source.split("\\s*");
    }

    public String getStringAfter(int wordIndex)
    {
        int startAt = wordIndex + 1;
        if (startAt >= words.length)
            return "";

        StringBuilder sb = new StringBuilder();
        for (int i = startAt; i < words.length; i++)
        {
            sb.append(words[i]).append(" ");
        }
        return sb.toString();
    }

    public String getStringWithout(int indexToRemove)
    {
        if (indexToRemove >= words.length)
        {
            return "";
        }
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < words.length; i++)
            if (i != indexToRemove)
                sb.append(words[i]).append(" ");
        return sb.toString();
    }
}
```

您还需要在 WordMatcher 内部添加一些方法来帮助识别任何匹配的位置。清单 17-18 显示了必要的方法，清单 17-1 显示了 WordMatcher 的其余部分。

### 清单 17-18：WordMatcher 中用于识别匹配位置的其他方法

```
public int isInAt(String [] wordsIn)
{
    int which = NOT_IN;
    for (String word : wordsIn)
        which = isInAt(word);
    if (which != NOT_IN)
    {
        break;
    }
    return which;
}

public int isInAt(String wordCheck)
{
    int which = NOT_IN;
    int ct = 0;
    for (String word : words)
        if (word.equals(wordCheck))
        {
            which = ct;
            break;
        }
    ct++;
    return which;
}
```

使用这两个实用工具，您可以实现位置感知匹配。清单 17-19 显示了“添加”，清单 17-20 显示了“移除”，清单 17-21 显示了“比较卡路里”。

匹配“移除”和“添加”需要相同的第一步。首先，代码识别“添加”或“移除”。然后，代码处理“添加”或“移除”单词之后的剩余文本。对于“添加”，代码将所有剩余字符串作为自由文本，并将其用作新食物名称。对于“移除”，代码将剩余字符串与食物数据库匹配，并将最佳匹配识别为要移除的食物。例如，在处理用户语句“移除红葡萄”时，代码将识别“移除”，然后将剩余的“红葡萄”字符串传递给食物数据库。

选择命令单词之后的文本允许代码忽略用户在静态命令单词之前可能添加的任何单词。例如，用户可能会说“苹果 移除 葡萄”之类的话。如果语音提示在用户说别的话时出现，就可能发生这种情况。非顺序方法可能会出现问题，移除苹果而不是葡萄，因为苹果出现的次数和葡萄一样多，而且它出现在前面。相比之下，使用顺序方法，代码可以忽略命令单词之前的任何单词，从而正确地忽略苹果并仅考虑葡萄。

对于比较食物，代码需要在同一搜索字符串中识别两种食物。如果没有顺序，可能会导致错误匹配。例如，如果用户通过说“apple avocado”来执行比较命令，FTS 查询可能会返回两种 apple，而不是 apple 和 avocado。为处理此问题，清单 17-21 中的代码执行两次查询。代码在第二次查询之前移除第一个匹配的单词。对于输入“apple avocado”，移除第一个匹配项 apple，允许代码在第一次查询中识别 apple，在第二次查询中识别 avocado。

### 清单 17-19：使用命令“添加”之后的自由文本作为食物名称创建新 Food

```
public Food addFreeText(String toMatch)
{
    Food toAdd = null;
    WordList wordList = new WordList(toMatch);
    WordMatcher dc = new WordMatcher("add");
    int matchIndex = dc.isInAt(wordList.getWords());
    if (matchIndex >= 0)
    {
        String freeText = wordList.getStringAfter(matchIndex);
        if (freeText.length() > 0)
        {
            Log.d(TAG, "matched add " + freeText);
            toAdd = new Food(freeText);
        }
    }
    return toAdd;
}
```

### 清单 17-20：选择命令“移除”之后提到的食物作为要移除的食物

```
public Food removeExistingFood(String toMatch)
{
    Food removed = null;
    WordList wordList = new WordList(toMatch);
    WordMatcher dc = new WordMatcher("remove");
    int matchIndex = dc.isInAt(wordList.getWords());
    if (matchIndex > 0) {
        String freeText = wordList.getStringAfter(matchIndex);
        FtsIndexedFoodDatabase food = 
            FtsIndexedFoodDatabase.getInstance(null);
        List<MatchedFood> match = 
            food.retrieveBestMatch(freeText, false, true, false);
        if (match.size() > 0) {
            Food toRemove = match.get(0).getFood();
            Log.d(TAG, "matched remove " + toRemove);
            removed = toRemove;
        }
    }
    return removed;
}
```

### 清单 17-21：通过运行两次查询比较两种食物

```
public String compareCalories(String toMatch) {
    String comparison = null;
    FtsIndexedFoodDatabase food = FtsIndexedFoodDatabase.getInstance(null);
    List<MatchedFood> match = 
        food.retrieveBestMatch(toMatch, false, true, false);
    if (match.size() > 0) {
        MatchedFood matchedFood = match.get(0);
        Food firstMatch = matchedFood.getFood();
        // remove the first term of the matched string so
        // that the food won't be matched again
        WordList wordlist = new WordList(toMatch);
        String withoutFirstMatch = 
            wordlist.getWordsWithoutFirstWord(
                matchedFood.getFirstMatchTermIndex());
        List<MatchedFood> matchSecond = 
            food.retrieveBestMatch(withoutFirstMatch, false, true,
                false);
        if (matchSecond.size() > 0) {
            Food secondMatch = matchSecond.get(0).getFood();
            Log.d(TAG, "matched compare: " + firstMatch + " with "
                + secondMatch);
            comparison = 
                makeComparisonResultString(firstMatch, secondMatch);
        }
    }
    return comparison;
}

