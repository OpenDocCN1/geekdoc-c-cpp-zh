
- &lt; 是左尖括号（“小于”）
- &gt; 是右尖括号（“大于”）

设置 TextBlock 的 Text 属性的另一种方法是将元素分为开始标记和结束标记，并将文本指定为内容：

```
<TextBlock >
    Hello, Windows 8!
</TextBlock>
```

正如我将在第 2 章中讨论的那样，将文本作为 TextBlock 的内容并不完全等同于设置 Text 属性。它实际上更强大。但即使不利用其他功能，将文本作为内容指定对于显示大量文本也很有用，因为与处理引用文本相比，你不必太担心多余的空白。WrappedText 项目通过将此文本指定为 TextBlock 的内容来显示整个段落：

项目：WrappedText 文件：BlankPage.xaml（摘录）

```
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBlock FontSize="48"
        TextWrapping="Wrap">
    For a long time I used to go to bed early. Sometimes, when I had put out
    my candle, my eyes would close so quickly that I had not even time to
    say "I'm going to sleep." And half an hour later the thought that it was
    time to go to sleep would awaken me; I would try to put away the book
    which, I imagined, was still in my hands, and to blow out the light; I
    had been thinking all the time, while I was asleep, of what I had just
    been reading, but my thoughts had run into a channel of their own,
    until I myself seemed actually to have become the subject of my own
    book: a church, a quartet, the rivalry between François I and Charles V.
    This impression would persist but it would be disturbed by me falling
    asleep again; then, as I slept, I thought of the book, and it did not
    disturb my mind, but it lay like scales upon my eyes and prevented them
    from registering the fact that the candle was no longer burning. Then
    it would begin to seem unintelligible, as the thoughts of a former
    existence must be to a reincarnate spirit; the subject of my book would
    separate itself from me, leaving me free to choose whether I would form
    part of it or no; and at the same time my sight would return and I
    would be astonished to find myself in a state of darkness, pleasant and
    restful enough for the eyes, and even more, perhaps, for my mind, to
    which it appeared incomprehensible, without a cause, a matter dark indeed.
    </TextBlock>
</Grid>
```

注意 TextWrapping 属性。默认值是 TextWrapping.NoWrap 枚举成员；Wrap 是唯一的替代项。你还可以将 TextAlignment 属性设置为 TextAlignment 枚举的成员：Left、Right 或 Center。虽然 TextAlignment 枚举还包含 Justify 成员，但当前版本的 Windows Runtime 不支持它。

你可以以纵向模式或横向模式运行此程序：

很长一段时间我都习惯早睡。有时，当我吹灭蜡烛后，我的眼睛会如此迅速地合上，以至于我甚至来不及说“我要睡觉了。”半小时后，该去睡觉的想法会唤醒我；我会试图放下那本我以为还在手中的书，并吹灭灯光；我一直在思考，在睡觉时，我刚刚读过的内容，但我的思绪已自成一条河道，直到我本人似乎真的成了自己书的主题：一座教堂，一个四重奏，弗朗索瓦一世与查理五世之间的竞争。这种印象在醒来后会持续片刻；它并没有打扰我的心思，而是像鳞片一样覆盖在我的眼睛上，阻止它们意识到蜡烛已不再燃烧的事实，

如果你的显示器响应方向变化，文本会自动重新格式化。Windows Runtime 会在空格或连字符处换行，但不会在不间断空格 (&#x00A0;) 或不间断连字符 (&#x2011;) 处换行。任何软连字符 (&#x00AD;) 都会被忽略。

XAML 中的不是每个元素都支持类似 TextBlock 的文本内容。例如，你不能在 Page 或 Grid 中包含文本内容。

但是 Grid 可以支持多个 TextBlock 子元素。OverlappedStackedText 项目在 Grid 中有两个颜色和字体大小不同的 TextBlock 元素：

```
Project: OverlappedStackText | File: BlankPage.xaml
<Grid Background="Yellow">
    <TextBlock Text="9"
        FontSize="864"
        Foreground="Red"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
    <TextBlock Text="Windows"
        FontSize="192"
        FontStyle="Italic"
        Foreground="Blue"
        HorizontalAlignment="Center"
        VerticalAlignment="Center" />
</Grid>
```

结果如下：

![](img/9d61d99743d35bdf4f16b955a5508be2_30_0.png)

请注意，第二个元素在视觉上位于第一个元素之上。这通常被称为“Z 顺序”，因为在三维坐标空间中，一条想象中的 Z 轴从屏幕射出。在第 4 章中，你将看到一种覆盖此行为的方法。

当然，覆盖并不是显示多个文本项的通用解决方案！在第 5 章中，你将看到如何为布局目的在 Grid 中定义行和列，但在单元格 Grid 中组织多个元素的另一种方法是使用 HorizontalAlignment 和 VerticalAlignment 的各种值来防止它们重叠。InternationalHelloWorld 程序以九种不同的语言显示“hello, world”。（谢谢 Google 翻译！）

```
Project: InternationalHelloWorld | File: BlankPage.xaml (excerpt)
<Page
    x:Class="InternationalHelloWorld.BlankPage"
    ...
    FontSize="40">
    <Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
        <!-- Chinese (simplified) -->
        <TextBlock Text="你好，世界。"
            HorizontalAlignment="Left"
            VerticalAlignment="Top" />
        <!-- Urdu -->
        <TextBlock Text="السلام علیکم۔"
            HorizontalAlignment="Center"
            VerticalAlignment="Top" />
        <!-- Japanese -->
        <TextBlock Text="こんにちは、世界中のみなさん"
            HorizontalAlignment="Right"
            VerticalAlignment="Top" />
<!-- Hebrew -->
<TextBlock Text="שלום, עולם"
           HorizontalAlignment="Left"
           VerticalAlignment="Center" />

<!-- Esperanto -->
<TextBlock Text="Saluton, mondo"
           HorizontalAlignment="Center"
           VerticalAlignment="Center" />

<!-- Arabic -->
<TextBlock Text="مرحبا بالعالم"
           HorizontalAlignment="Right"
           VerticalAlignment="Center" />

<!-- Korean -->
<TextBlock Text="안녕하세요, 세상"
           HorizontalAlignment="Left"
           VerticalAlignment="Bottom" />

<!-- Russian -->
<TextBlock Text="Здравствуй, мир"
           HorizontalAlignment="Center"
           VerticalAlignment="Bottom" />

<!-- Hindi -->
<TextBlock Text="नमस्ते दुनिया,"
           HorizontalAlignment="Right"
           VerticalAlignment="Bottom" />

    </Grid>
</Page>
```

请注意在根元素中设置的 FontSize 属性，它适用于所有九个 TextBlock 元素。属性继承显然是减少 XAML 中重复的一种方法，你还将在下一章中看到其他方法。

![](img/9d61d99743d35bdf4f16b955a5508be2_32_0.png)

## 多媒体也是

到目前为止，你已经看到了文本和位图形式的问候。HelloAudio 项目从我的网站上的一个文件播放音频问候。我使用 Windows 8 录音机应用程序制作了录音，它会自动以 WMA 格式保存。XAML 文件如下：

```
Project: HelloAudio | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <MediaPlayer Source="http://www.charlespetzold.com/pw6/AudioGreeting.wma"
        VerticalAlignment="Center" />
</Grid>
```

MediaPlayer 类派生自 Control，并具有自己的内置用户界面，该界面会自动淡出，直到你用鼠标或手指在其上轻扫。或者，你可以使用 MediaElement 来播放声音。MediaElement 是 FrameworkElement 的派生类，本身没有用户界面，尽管它提供了足够的信息供你构建自己的界面。

你可以使用 MediaPlayer 或 MediaElement 来播放电影。HelloVideo 程序从我的网站播放视频：

```
Project: HelloVideo | File: BlankPage.xaml (excerpt)
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <MediaPlayer Source="http://www.charlespetzold.com/pw6/VideoGreeting.wma" />
</Grid>
```
