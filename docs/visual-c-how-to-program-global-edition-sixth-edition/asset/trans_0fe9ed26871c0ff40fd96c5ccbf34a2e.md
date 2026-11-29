
- f) 始终最好使用字符串，而不是 StringBuilder，因为包含相同值的字符串将引用同一个对象。
- g) 字符串方法 toUpper 创建首字母大写的新字符串。

## 16.2 在以下每个语句中填空：

- a) 要连接字符串，请使用运算符 ______、StringBuilder 方法 ______ 或字符串方法 ______。
- b) StringBuilder 方法 ______ 首先格式化指定字符串，然后将其连接到 StringBuilder 的末尾。
- c) 如果 Substring 方法调用的参数超出范围，将引发 ______ 异常。
- d) 格式字符串中的 C 表示将数字作为 ______ 输出。

## 自测练习答案

16.1 a) 正确。b) 错误。字符串是不可变的；创建后无法修改。StringBuilder 对象在创建后可以修改。c) 错误。EnsureCapacity 只是确保当前容量至少为方法调用中指定的值。d) 正确。e) 正确。f) 错误。如果要修改字符串，应使用 StringBuilder。g) 错误。字符串方法 toLower 创建所有字母均大写的新字符串。

16.2 a) +, Append, Concat. b) AppendFormat c) ArgumentOutOfRangeException. d) 货币。

## 练习

### 16.3 (显示子字符串)
编写一个应用程序，使用字符串方法 Substring 显示用户输入字符串中 ListBox 内的所有可能子字符串。还要制作一个 Clear 按钮以重置所有字段。

### 16.4 (随机句子和故事撰写器)
编写一个应用程序，使用随机数生成来创建句子。使用名为 article、noun、verb 和 preposition 的四个字符串数组。按以下顺序从每个数组中随机选择一个单词来创建句子：article、noun、verb、preposition、article、noun。每选出一个单词，就将其连接到句子中之前的单词。单词之间应用空格分隔。输出句子时，应以大写字母开头并以句号结尾。程序应生成 10 个句子并将其输出到文本框中。
冠词应填充如下：冠词数组包含 "the"、"a"、"one"、"some" 和 "any"；名词数组应包含名词 "boy"、"girl"、"dog"、"town" 和 "car"；动词数组应包含过去式动词 "drove"、"jumped"、"ran"、"walked" 和 "skipped"；介词数组应包含介词 "to"、"from"、"over"、"under" 和 "on"。

### 16.5 (猪拉丁文)
编写一个应用程序，将英语短语编码为猪拉丁文。猪拉丁文是一种常用于娱乐的编码语言。形成猪拉丁文短语的方法存在许多变体。为简单起见，请使用以下算法：
要将每个英语单词翻译成猪拉丁文单词，请将英语单词的首字母放在单词末尾，并添加字母 "ay"。因此，单词 "jump" 变为 "umpjay"，单词 "the" 变为 "hetay"，单词 "computer" 变为 "omputercay"。单词之间的空格保持不变。假设如下：英语短语由空格分隔的单词组成，没有标点符号，且所有单词都有两个或更多字母。允许用户输入一个句子。使用本章讨论的技术将句子分成单独的单词。方法 GetPigLatin 应将单个单词翻译成猪拉丁文。在文本框中实时显示所有转换后的句子。

### 16.6 (从五字母单词中生成所有可能的三字母单词)
编写一个程序，从用户处读取一个五字母单词，并生成可从该五字母单词的字母中派生的所有可能三字母组合。例如，从单词“bathe”生成的三字母单词包括常用单词“ate”、“bat”、“bet”、“tab”、“hat”、“the”和“tea”，以及三字母组合“bth”、“eab”等。

### 16.7 (计算元音、辅音和特殊字符)
编写一个程序，统计给定字符串中元音、辅音和特殊字符的数量。针对用户输入的任意字符串执行此操作。

## 能产生影响的练习

### 16.8 (项目：使用更健康食材烹饪)
美国的肥胖率正以惊人的速度增加。查看疾病控制与预防中心 (CDC) 在 http://stateofobesity.org/adult-obesity/ 上的地图，该地图显示了过去 20 年美国的肥胖趋势。随着肥胖率的上升，相关问题（例如，心脏病、高血压、高胆固醇、2 型糖尿病）的发生率也随之增加。编写一个程序，帮助用户在烹饪时选择更健康的食材，并帮助对某些食物（例如，坚果、麸质）过敏的人找到替代品。程序应从用户处读取食谱，并为部分食材建议更健康的替代品。为简单起见，您的程序应假设食谱中没有茶匙、杯和汤匙等度量的缩写，并且使用数字表示数量（例如，1 个鸡蛋，2 杯），而不是拼写出来（one egg，two cups）。图 16.16 显示了一些常见的替代品。程序应显示类似“在对饮食做出重大改变之前，请务必咨询您的医生”的警告。

| 食材 | 替代品 |
| :--- | :--- |
| 1 cup sour cream | 1 cup yogurt |
| 1 cup milk | 1/2 cup evaporated milk and 1/2 cup water |
| 1 teaspoon lemon juice | 1/2 teaspoon vinegar |
| 1 cup sugar | 1/2 cup honey, 1 cup molasses or 1/4 cup agave nectar |
| 1 cup butter | 1 cup margarine or yogurt |
| 1 cup flour | 1 cup rye or rice flour |
| 1 cup mayonnaise | 1 cup cottage cheese or 1/8 cup mayonnaise and 7/8 cup yogurt |
| 1 egg | 2 tablespoons cornstarch, arrowroot flour or potato starch or 2 egg whites or 1/2 of a large banana (mashed) |
| 1 cup milk | 1 cup soy milk |
| 1/4 cup oil | 1/4 cup applesauce |
| white bread | whole-grain bread |

图 16.16 常见食材替代品。

您的程序应考虑到替代并不总是一对一的。例如，如果蛋糕食谱要求三个鸡蛋，则合理地可以使用六个蛋白代替。度量和替代品的转换数据可以从以下网站等获取：
http://chinesefood.about.com/od/recipeconversionfaqs/f/usmetricrecipes.htm
http://www.pioneerthinking.com/eggsub.html
http://www.gourmetsleuth.com/conversions.htm

您的程序应考虑用户的健康问题，例如高胆固醇、高血压、减肥、麸质过敏等。对于高胆固醇，程序应建议鸡蛋和乳制品的替代品；如果用户希望减肥，应建议糖等食材的低卡路里替代品。

### 16.9 (项目：垃圾邮件扫描器)
垃圾邮件（或垃圾电子邮件）每年给美国组织带来数十亿美元的损失，用于垃圾邮件预防软件、设备、网络资源、带宽和生产力损失。在线研究一些最常见的垃圾邮件和单词，并检查您自己的垃圾邮件文件夹。创建一个包含垃圾邮件中常见的 30 个单词和短语的列表。编写一个应用程序，用户在其中输入电子邮件消息。然后，扫描消息中的每个 30 个关键字或短语。消息中每出现一个这样的关键字或短语，就为消息的 "spam score" 加一分。接下来，根据消息获得的分数，评估消息是垃圾邮件的可能性。

### 16.10 (项目：短信语言)
短消息服务 (SMS) 是一种通信服务，允许在手机之间发送不超过 160 个字符的文本消息。随着全球手机使用的普及，SMS 在许多发展中国家被用于政治目的（例如，投票意见和反对）、报告自然灾害新闻等。例如，请查看 comunicia.org/radio2.0/archives/87。由于短信长度有限，短信语言——即移动短信、电子邮件、即时消息等中常见单词和短语的缩写——经常被使用。例如，"in my opinion" 在短信语言中是 "IMO"。在线研究短信语言。编写一个程序，用户可以使用短信语言输入消息，然后程序将其翻译成英语（或您自己的语言）。还应提供一种机制，将用英语（或您自己的语言）编写的文本翻译成短信语言。一个潜在问题是，一个短信缩写可能扩展为各种短语。例如，IMO（如上文所用）也可以代表 "International Maritime Organization"、"in memory of" 等。
