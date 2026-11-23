

## 通过索引改进单词识别

单词识别的效果取决于语音识别器成功理解用户语音的程度。识别器受到限制，因为它无法理解所有单词。此外，识别器成功识别的几率还受到这样一个事实的复杂影响：识别器倾向于更容易识别某些单词而非其他单词。你的应用对识别器偏向性的唯一控制是选择最合适的 LANGUAGE_MODEL 参数。通常，识别器的偏向性有所帮助，因为它让 Android 能够理解用户常说的话。然而，有时应用需要理解不常见的单词。

识别器的偏向性和单词识别准确性可能导致应用根本无法识别某些单词，或很难识别某些单词。如果用户期望应用识别其无法识别的单词，用户可能会陷入应用不理解且用户不知道原因的无休止的令人沮丧的循环中。

如果你事先知道静态命令字，就可以避免这类难以理解的单词。然而，你无法事先知道动态命令，因此你的应用最终可能会遇到生僻单词。如果你希望应用在这些情况下正常工作，你需要对命令字进行索引，以便你的应用可以无论怎样都匹配它们。

不幸的是，确定哪些单词难以理解的唯一方法是试错。Android 不会发布必要的信息，而且更重要的是，识别器的性能可能会随时间而变化。

### 某些类型的单词难以理解：

- 生僻单词：人们不常使用的单词。例如，Android 几乎从不理解单词“cumin”。图 17-1 展示了尝试说出“cumin”以及 Android 识别的内容。如图 17-1 所示，应用无法精确匹配“cumin”，不过第六个结果附近的与符号（&）表明，通过使用索引，应用能够将“cumin”与“canon”匹配。

- 造词：用户可能会说出造词或缩写，并期望应用理解。识别器能识别许多短语，甚至似乎会用它不认识的单词的语音解释来回复。不过，有时语音识别器要么不理解某些单词，要么不能以你期望的方式准确理解。这种情况比你想象的更容易遇到。例如，常见的缩写“decaf”对识别器来说难以理解，即使理解了，它也会返回带有多余 f 的“decaff”。添加 f 的这种细微差异会导致清单 17-1 中的 WordMatcher 失败。要获得正确匹配，你需要改用 StemmedWordMatcher 或 SoundsLikeWordMatcher，本章后面将对其进行描述。

- 同音词：同音词是拼写不同但发音相同的两个单词。如果你的应用正在搜索一个同音词，且所需含义是生僻的，那么它可能需要进行更多处理。幸运的是，Android 通常会返回同音词的所有版本。例如，说出“thyme”时，识别器会返回“time, timer, times, thyme”。如你所见，正确单词出现在返回的值中。然而，正确单词使用频率较低，因此位于列表末尾。

  不过，Android 不一定总是返回所有同音词。例如，如果你说“feint”，识别器会返回“faint”而从不返回“feint”。“raze”的情况也是如此。

- 录制质量差的单词：用户可能说话不清楚，或引入其他音频干扰。在这种情况下，识别出的单词可能与命令字相似，但不会完全相同。

如前所述，某些类型的单词和条件会阻止识别器理解用户说的话。在某些情况下，如果用户再试一次，问题可以解决。在其他情况下，无论用户尝试多少次，识别器都根本无法工作。此外，你可能更希望你的应用对用户说的话做出最佳猜测，而不是让他们重试。

识别无法识别的内容或做出最佳猜测的唯一方法是通过索引将命令字归约为更通用的形式。索引可以导致两个略有不同的单词映射到同一通用形式。结果是，字符串不完全相同的单词仍然可以匹配。例如，一个简单的索引方案可能是将所有单词归约为其首字母。这样的方案会将“apple, apples, and appeal”索引为“a”，这将允许应用将它们视为相同。

使用索引需要考虑以下权衡：允许对单词的索引形式进行匹配会降低识别失败率，但可能会增加识别错误命令的可能性。用户有时可能会容忍或对应用做出错误响应感到恼火。你从用户那里得到的反馈取决于语音命令的任务。例如，如果命令的结果是更改难以撤销的内容，用户将不愿容忍失败，索引可能不合适。然而，如果命令的结果仅是说出一个短语，用户很可能轻易忽略说出的文本，而不会对任何错误响应感到恼火。

你可以使用多种字符串操作来进行索引。两种特别有用的方法是词干提取和语音索引。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_447_0.png)

FIGURE 17-4: 说出“cumin”时的识别和语音匹配结果

## 词干提取

词干提取是一种依赖于语言的语言处理类型，通过去除后缀将单词归约为其词根。例如，词干提取器将所有这些单词归约为同一词根：“walk, walks, walked, walking”。虽然识别器有时会在其识别结果中包含单词变体，例如“walk and walks”，但它可能无法提供你的应用所需的变体。

幸运的是，各种语言的词干提取器代码可免费获得。许多实现提供标准的 Porter 词干提取器，但有些提供性能更好的词干提取器。像 Lucene 的 analyzers 项目 (http://lucene.apache.org/core/old_versioned_docs/versions/3_5_0/api/contrib-analyzers/) 这样的第三方库为许多语言提供了词干提取器，而 SQLite 为其全文搜索（FTS）机制提供了词干提取器选项。清单 17-3 展示了利用 Lucene 的 org.tartarus.snowball.ext.EnglishStemmer 实现 WordMatcher 的代码。

### 应该使用哪个 Lucene 词干提取器

org.tartarus.snowball.ext.EnglishStemmer 作为 Lucene snowball contrib 项目中的一个小 jar 包提供。你可以从 http://archive.apache.org/dist/lucene/java/3.0.3 下载它。在较新版本的 Lucene 中，同一个类作为 Lucene analyzers contrib 项目的一部分提供。使用 analyzers 的缺点是它的体积比 3.0.3 的 snowball jar 更大。然而，使用较新版本的 Lucene 允许你使用不同的词干提取器实现，例如 KStemmer，以及其他文本索引方法，例如 EnglishPossessiveFilter。因此，将较大的 analyzer jar 包包含在你的应用中可能是值得的。

### 清单 17-3: 按词干比较单词

```
//Note: org.tartarus is part of the lucene snowball contrib project in 3.0.3 and
//analyzers contrib project in versions 3.1.0 and greater
import org.tartarus.snowball.ext.EnglishStemmer;

public class StemmedWordMatcher extends WordMatcher
{
    public StemmedWordMatcher(String... wordsIn)
    {
        this(Arrays.asList(wordsIn));
    }

    public StemmedWordMatcher(List<String> wordsIn)
    {
        super(encode(wordsIn));
    }

    private static List<String> encode(List<String> input)
    {
        List<String> encoded = new ArrayList<String>();
        for (String in : input)
        {
            encoded.add(stem(in));
        }
        return encoded;
    }

    @Override
    public boolean isIn(String word)
    {
        return super.isIn(stem(word));
    }
```

