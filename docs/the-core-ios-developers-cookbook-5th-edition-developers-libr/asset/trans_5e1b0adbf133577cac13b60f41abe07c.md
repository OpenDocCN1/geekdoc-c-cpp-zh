
```
// Set Aspect
#define CONSTRAIN_ASPECT(VIEW, ASPECT) \
[VIEW addConstraint:[NSLayoutConstraint \
constraintWithItem:VIEW attribute:NSLayoutAttributeWidth \
relatedBy:NSLayoutRelationEqual toItem:VIEW attribute:NSLayoutAttributeHeight \
multiplier:(ASPECT) constant:0.0f] \

```

```
// Item ordering
#define CONSTRAIN_ORDER_H(PARENT, VIEW1, VIEW2) \
[PARENT addConstraints:[NSLayoutConstraint \
constraintsWithVisualFormat: @"H:[*(VIEW1*)]->=0-[*(VIEW2*)]" \
options:0 metrics:nil \
views:NSDictionaryOfVariableBindings(VIEW1, VIEW2)]]
#define CONSTRAIN_ORDER_V(PARENT, VIEW1, VIEW2) \
[PARENT addConstraints:[NSLayoutConstraint \
constraintsWithVisualFormat: @"V:[*(VIEW1*)]->=0-[*(VIEW2*)]" \
options:0 metrics:nil \
views:NSDictionaryOfVariableBindings(VIEW1, VIEW2)]]
```

## 摘要

本章介绍 iOS 的 Auto Layout 功能。在进入下一章之前，这里有一些想法可以随身携带：

- 你可能仍在以支柱、弹簧和可变尺寸的方式思考，但 Apple 的 Auto Layout 系统提供了更好的控制和强大的功能，并拥有更可扩展的工具。
- IB 提供了一套出色的布局工具。然而，基于约束的代码界面也是可行且易于使用的。无论你是以可视化方式还是编程方式指定约束，布局系统都能让你对视图实现出色的控制。
- 使用约束的一大好处是，你不再需要为界面采用特定分辨率的解决方案。是的，你在平板上的用户体验可能与 iPhone 系列中的某款设备大不相同，但与此同时，这些新工具让你可以在同一移动系列内针对不同窗口（以及可能的屏幕）尺寸进行设计。这些简单规则中隐藏着大量灵活性和强大功能。
- 开始将阴影等视觉装饰纳入你的常规设计流程。对齐矩形可确保无论你在框架中添加任何次级视图元素，用户界面都能正确设置。
- 将可视化格式字符串保留用于一般视图布局，并使用视图到视图的关系处理细节。两种方法都扮演重要角色，都不应从你的设计手册中省略。

## 文本输入

有些人可能会贬低基于触摸的设备系列中文本输入的实用性。毕竟，用户已经可以通过简单手势传达大量信息。然而，文本扮演着重要角色，尤其是当移动用户离开办公室和家庭进行日常计算交互时。用户因多种原因需要在屏幕上输入和阅读字符。文本允许用户登录账户、查看和回复电子邮件、指定 URL 并阅读它们指向的网页，等等。Apple 出色的预测键盘将文本输入转变为一个简单且相当可靠的过程；其类和框架提供了强大的方式，可在你的应用程序中呈现和操作文本。

iOS 7 很容易被视作“文本”更新。Apple 去除了厚重的纹理、用户界面（UI）装饰和阴影，现在将注意力集中在内容上。在许多甚至大多数情况下，该内容就是文本。这种设计重点，加上自 iOS 诞生以来文本布局和渲染引擎最重要的更新——新的 Text Kit 技术，揭示了文本对 iOS 生态系统的重要性。

从呈现到输入，Text Kit 为文本系统带来了基础性变化。你可以完全控制文本渲染，包括许多以前需要深入研究被称为 Core Text 的黑暗魔法的属性，例如字距和行距。UIKit 文本和文本输入控件现在构建在 Text Kit 之上。而 Text Kit 又构建在 Core Text 之上。

虽然全面研究 Text Kit 的功能超出了本书的范围，但它提供的灵活性和强大功能值得欢迎并值得探索。

本章介绍支持广泛解决方案的文本配方。你将了解控制键盘、使屏幕元素“具备文本感知”、扫描文本、格式化文本和编辑文本。本章为你在使用文本输入时会遇到的常见问题提供了实用配方。

## 配方：收起 UITextField 键盘

关于较小设备和 UITextField 控件，一个常被问到的问题是：“用户完成输入后，我如何收起键盘？”没有内置方法可以自动检测用户已停止输入并作出响应。然而，当用户完成 UITextField 内容的编辑时，键盘确实应该消失。iPad 提供了收起键盘的按钮，但 iPhone 和 iPod touch 没有。

幸运的是，无论平台如何，响应文本字段编辑结束只需很少的工作。你可以通过允许用户点击 Done，然后放弃第一响应者状态来实现。放弃第一响应者会将键盘移出视野，如配方 6-1 所示。以下是实现此方法的几个要点：

- 将返回键类型设置为 UIReturnKeyDone 会用 Done 一词替换 Return。你可以在 Interface Builder（IB）的 Attributes 检查器中执行此操作，或通过赋值给文本字段的 returnKeyType 属性来完成。使用 Done 样式的返回键可以告诉用户如何完成编辑，而不是仅仅依赖用户曾在非移动系统上使用过类似方法这一事实。图 6-1 显示了一个带有 Done 键的键盘。

![](img/7fb1770b24e24978c260ab0c4aeba5d4_251_0.png)

图 6-1 将 Return 键的名称设置为 Done（左）会告诉用户如何完成字段编辑。你可以直接在代码中指定，或使用 IB 的文本字段 Attributes 检查器来自定义文本字段的外观和行为。

- **成为委托。** 你可以通过代码设置文本字段的 `delegate` 属性为你的视图控制器，或者在 IB 中右键单击文本字段并在那里进行赋值。确保你的视图控制器声明并实现 `UITextFieldDelegate` 协议。

- **实现 `textFieldShouldReturn:` 方法。** 此方法捕获所有返回键按下事件，无论它们如何命名。使用此方法放弃第一响应者并隐藏键盘，直到用户触摸另一个文本字段或文本视图。

**注意**

你也可以使用 `textFieldShouldReturn:` 在按下返回键时执行操作，同时收起键盘。

你的代码需要处理每一点，以为你的 `UITextField` 实例创建流畅的交互过程。

### 阻止键盘收起

正如你可以掌控键盘收起一样，你的代码也可以阻止该操作。当当前响应者不支持文本时，视图控制器可以强制键盘保留在屏幕上。为此，重写 `disablesAutomaticKeyboardDismissal` 方法。该方法返回一个布尔值，用于允许或禁止键盘收起。

### 文本特性属性

文本字段实现 `UITextInputTraits` 协议。该协议提供八个属性，你可以通过设置它们来定义字段处理文本输入的方式：

- **autocapitalizationType**——定义文本自动大写样式。可用样式包括句首大写、单词大写、全大写和不自动大写。输入用户名和密码时避免使用大写。对于专有名称和街道地址条目字段，使用单词大写。

- **autocorrectionType**——指定文本是否受 iOS 自动更正功能影响。当此属性启用（设置为 `UITextAutocorrectionTypeYes`）时，iOS 会向用户建议替换单词。大多数开发者会为用户名字段和密码字段禁用自动更正，这样 iOS 就不会意外地将 myFacebookAccount 更正为例如 myofacial count。

- **spellCheckingType**——决定是否在用户输入时启用拼写检查。使用 `UITextSpellCheckingTypeYes` 启用，使用 `UITextSpellCheckingTypeNo` 禁用。拼写检查不同于自动更正，后者会在用户输入时就地更新项目。拼写检查会检测文本视图中的拼写错误项目并加下划线，为更正替换提供视觉提示。默认情况下，只要自动更正处于活动状态，拼写检查就会启用。
