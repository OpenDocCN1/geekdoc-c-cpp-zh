

属性列表。如果你希望偏好设置包含任何子视图，则需要向包中添加其他属性列表，并为每个子视图向 `Root.plist` 添加一个条目。本章后面将详细介绍此内容。

## 向项目中添加设置包

目前在 MonoDevelop 中添加设置包是一个两步过程：

- 1. 首先，你必须创建 `Settings.bundle`。为此，你需要右键单击 Project -> Add -> New Folder，然后将此文件夹命名为 Settings.bundle
- 2. 然后，右键单击 `Settings.bundle`，选择 Add -> New File -> XML -> Empty XML File，并将其命名为 `Root.plist`。

图 8-3 显示了 iPhone 主屏幕上的新建 XML 文件对话框。

![](img/8f0825854326e68f873b72966000c7ec_206_0.png)

图 8-3

## 设置属性列表

双击 `Root.plist` 即可打开属性列表编辑器。在此处，你可以编辑文件，并确保其格式正确，以便设置应用程序能够读取。在深入了解格式细节之前，最好先回顾一下属性列表的一些基础知识。所有属性列表都有一个节点类型为 `Dictionary` 的根节点。这意味着该节点使用键/值对存储项目，就像 `NSDictionary` 一样。`Dictionary` 节点的所有子节点都必须同时包含键和值。要成为有效的属性列表，你的 `Root.plist` 必须只有一个根节点，且所有其他节点都必须位于其下。

可以将多种不同类型的节点放入属性列表中。除了允许存储子节点的 `Dictionary` 节点外，还有 `Array` 节点，它们存储类似于 `NSArray` 的其他节点的有序列表。`Dictionary` 和 `Array` 类型是唯一可以包含其他节点的属性列表节点类型。还有许多其他节点类型用于存储数据。数据节点类型包括 `Boolean`、`Data`（Base64 编码的数据，例如 `NSData`）、`Date`、`Number` 和 `String`。

根节点下的第一个项目需要是 PreferenceSpecifiers，并且它是一个数组。此数组节点旨在保存一组字典节点，每个字典节点代表用户可以输入的单个偏好设置，或用户可以钻取的单个子视图。

在使用属性列表编辑器编辑 Root.plist 之前，你必须先在文本编辑器中打开此文件以设置好基础内容。以下代码展示了创建有效 Root.plist 所需的全部内容。将此代码就位后，你可以保存文件。如前所述，双击 Root.plist 时，它将打开属性列表编辑器，你的应用程序设置基础即已准备就绪。

```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/
PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Title</key>
    <string>AppSettings</string>
    <key>StringsTable</key>
    <string>Root</string>
    <key>PreferenceSpecifiers</key>
    <array>
        <dict>
            <key>Type</key>
            <string>PSGroupSpecifier</string>
            <key>Title</key>
            <string>Optional Title</string>
        </dict>
    </array>
</dict>
</plist>
```

图 8-4 显示了带有 Root.plist 基础内容的属性列表编辑器。

![](img/8f0825854326e68f873b72966000c7ec_207_0.png)

现在，你需要向 PreferenceSpecifiers 节点添加一个子项目。

- 1. 选中 PreferenceSpecifiers 节点，然后单击左上角的“添加子项”按钮。
- 2. 属性列表编辑器会为你创建一个名为 Item 0 的项目。你需要确保它的类型为 Dictionary。
- 3. 你需要告诉设置应用程序此项目的类型，因此需要选中此新创建的项目，并再次单击“添加子项”按钮。此项目的键为 Type，类型为 String，值为 PSGroupSpecifier。

PSGroupSpecifier 用于指示新组的开始。此项目之后的每个项目都属于同一组，直到找到下一个 PSGroupSpecifier 为止。设置应用程序使用分组的 UITableView 来显示设置，PSGroupSpecifier 项目的 Title 键用作 UITableView 分区标题文本。但是，Title 键是可选的，不是必需的。

> 你需要确保 PreferenceSpecifiers 节点中的第一个项目始终是 PSGroupSpecifier 项目，因为每个有效的 Root.plist 都至少需要一个 PSGroupSpecifier 项目。

图 8-5 显示了带有 PSGroupSpecifier 项目基础内容的属性列表编辑器。

![](img/8f0825854326e68f873b72966000c7ec_208_0.png)

## 添加文本字段

现在，Root.plist 的所有基础内容都已就绪，你可以继续添加一些用于收集输入的字段。你可以从最简单且最常用的项目开始，即文本字段。

- 1. 你需要向 PreferenceSpecifiers 节点添加另一个子项；但是，你不能直接选择 PreferenceSpecifiers 节点并单击“添加子项”，因为这会将新项目插入到 PSGroupSpecifier 项目上方，这会导致你的 Root.plist 无效，因为该项目必须位于组内。为此，你需要确保 PSGroupSpecifier 项目处于折叠状态。你可以通过单击项目旁边的展开指示器来实现这一点。选中该项目，你应该会在最右侧看到一个加号图标。单击此图标会在正确位置添加一个新项目。

图 8-6 显示了属性列表编辑器，其中 PSGroupSpecifier 项目处于折叠和选中状态，以便你可以在正确位置添加新项目。

![](img/8f0825854326e68f873b72966000c7ec_209_0.png)

图 8-6

- 2. 默认情况下，此新节点的类型为 String，但这不是你想要的。PreferenceSpecifiers 数组中的每个项目都必须是 Dictionary 类型。你可以通过单击 Type 下方的 String 并将其更改为 Dictionary 来更改此类型。
- 3. 现在，你需要展开此新项目，以便向其中添加适当的子节点，让设置应用程序知道此字段应如何显示和操作。单击项目旁边的展开图标，使其向下指。目前它不会显示任何内容，因为你还没有子节点，但这会启用“添加子节点”按钮。单击该按钮，新节点将出现在你的项目下方。此新节点的类型为 String，而这一次这正是你想要的。将键更改为 Type，并将值更改为 PSTextFieldSpecifier，这是你告诉设置应用程序希望用户如何编辑设置的方式——使用文本字段。
- 4. 你需要定义文本字段旁边显示的标签。单击行右侧带有加号图标的按钮，向字典中添加另一个项目。此节点的键应为 Title。你可以将此项目的类型保留为 String。移动到 Value 列，并将其设置为 Username。
- 5. 现在，单击行末尾的加号按钮，向字典中添加另一个项目。同样，首先要做的是更改此新条目的键。此条目的键为 key。这是你将与 NSUserDefaults 类一起用于检索和设置此设置值的键。因此，你还需要为键赋予一个值；在此示例中，使用 username。对于此文本字段，你还需要做两件事。因为它用于用户名，所以关闭自动大写和自动更正。正如你所知，用户名通常区分大小写，或者是 iPhone 可能会尝试自动更正的单词/短语。你希望防止这两种情况发生，以免让用户感到沮丧。
- 向 PSTextFieldSpecifier 项目添加另一个子行。此项目需要一个键为 AutocapitalizationType，值为 none。这是防止 iPhone 尝试自动大写在此文本字段中输入的任何内容的项目。
- 最后，此字段需要的最后一个项目需要一个键为 AutocorrectionType，值为 no。此项目防止 iPhone 尝试自动更正可能出现在此文本字段中的任何单词或短语。

图 8-7 显示了带有 PSTextFieldSpecifier 的属性列表编辑器，它在设置应用程序中创建一个标签为“Username”的文本字段。图 8-8 显示了可视化结果。

![](img/8f0825854326e68f873b72966000c7ec_210_0.png)

## 添加安全文本字段

你已经了解了为设置应用程序创建文本字段所需的基础知识。普通文本字段和安全字段之间只有一个区别，因此幸运的是，你可以复制并粘贴刚才创建的项目。选中该项目，按 Command+C，然后按 Command+V 将其粘贴进去。然后你会看到创建了一个新项目，它包含你刚才创建的文本字段项目的所有子节点。首先，你需要将标题值更改为 Password，并将键值更改为 password。

要使其成为安全文本字段，你需要为此字段添加一个额外的子节点。它需要一个名为 IsSecure 的键。你需要将其类型从 String 更改为 Boolean。请注意，值不是字符串，而是一个复选标记：选中表示 true，未选中表示 false。

![](img/8f0825854326e68f873b72966000c7ec_210_1.png)

