

## 为旧版应用添加 Fragment 支持

是否更新旧版应用，取决于开发团队的决定。非 Fragment 应用在可预见的未来应能继续无错误运行，这主要归功于 Android 团队在发布新平台版本时，一贯尽可能支持旧版应用的政策。以下是为拥有旧版应用并考虑是否修改现有代码的开发者提供的一些注意事项：

- 保持旧版应用原样，后果并不严重。你的应用将无法使用 Android 平台提供的最新、最棒的功能（用户会注意到这一点），但无需你做任何额外工作，它应该能像以前一样正常运行。如果你没有计划更新或升级旧版应用，这可能是一个非常合理的选择。屏幕空间可能被低效利用，这可能会带来问题，但不应产生新错误。

- 如果你的应用市场反响良好，并且随着 Android 平台的成熟你一直在对其进行更新，那么你更有可能希望考虑 Android Support Library 包。你的用户可能会要求这样做。你当然可以继续支持旧版应用，并创建一个使用新平台功能的独立改进版本，但这意味着要组织和管理不同的源代码分支和不同的应用程序包，这会使应用程序发布和报告变得复杂，更不用说维护和营销方面的复杂性了。最好是修改现有应用以使用 Android Support Library 包，并尽力保持单一代码库的可管理性。你组织的规模和资源可能是这里所述决策的影响因素。

- 仅仅因为你在应用中开始使用 Android Support Library 包，并不意味着你必须立即实现每个新功能（Fragment、加载器、工具栏等）。你可以简单地选择对你的应用最有意义的功能，并在团队有资源和意愿时，通过应用更新随时间添加其他功能。

- 选择不将代码更新到新控件，可能会让你的旧版应用与其他应用相比显得过时。如果你的应用已经完全定制且不使用系统默认控件——这在游戏和其他高度图形化的应用中很常见——那么它可能不需要更新。但是，如果你遵循系统默认控件、外观和感觉，那么为你的应用获得新外观可能更为重要。

## 在面向旧版平台的新应用中使用 Fragment

如果你刚开始开发新应用并计划面向一些旧版平台，将 Fragment 纳入设计是一个更容易做出的决定。如果你刚启动一个项目，几乎没有理由不使用它们，而且有不少理由应该使用它们：

- 无论你现在面向什么设备和平台，未来都会出现你无法预见的新设备和平台。Fragment 为你提供了灵活性，可以轻松调整用户界面屏幕工作流，而无需重写或重新测试所有应用程序代码。
- 尽早将 Android Support Library 包纳入你的应用中，意味着如果以后添加了其他重要平台功能，你将能够更新库并轻松开始使用它们。
- 通过使用 Android Support Library 包，你的应用不会那么快显得过时，因为你将纳入平台的较新功能，并将其提供给旧版平台上的用户。

### 将 Android Support 包链接到你的项目

Android Support Library 包只是一组静态支持库（可作为 .jar 文件获得），你可以将其链接到 Android 应用程序并使用。你可以使用 Android SDK Manager 下载 Android Support Library 包，然后将其添加到你选择的项目中。它是一个可选包，默认不链接。Android Support Library 包像其他一切一样有版本，并且会不时更新，添加新功能——更重要的是，修复错误。

你可以在 Android 开发者网站上了解最新版本包的更多信息：http://d.android.com/tools/support-library/index.html.

实际上有七个 Android Support 包：v4、v7、v8、v13、v17、Annotation 和 Design。v4 包旨在将 Honeycomb 及更高版本中引入的新类提供给 API Level 4（Android 1.6）及更早的平台版本。当你支持旧版应用时，这是你想要使用的包。v7 包提供 v4 包中没有的其他 API，用于支持一直到 API Level 7（Android 2.1）的较新功能；它组织为以下几组：appcompat、cardview、gridlayout、mediarouter、palette 和 recyclerview。v8 包提供 renderscript 包，以支持一直到 API Level 8（Android 2.2）的 Renderscript 计算。v13 包在运行于 API Level 13 及更高版本时，为某些项目（例如 FragmentCompat）提供更高效的实现。如果你面向 API Level 13 或更高版本，请改用此包。v17 包提供用于构建 TV 用户界面的小部件，例如 BrowseFragment、DetailsFragment、PlaybackOverlayFragment 和 SearchFragment。Annotation 包允许你向代码添加元数据注释，Design 包允许你添加 Material Design 模式和用户界面元素。

要在应用中使用 Android Support Library 包，请执行以下步骤：

1. 如果你使用 Android Studio 进行开发，请使用 Android SDK Manager 下载 Android Support Repository。Android Support Library 项目用于 Eclipse。
2. 在 Android Studio 的 Project 视图中找到你项目的 build.gradle 模块文件（而不是 build.gradle 项目文件）并打开该文件。
3. 在 dependencies 部分，使用适当的标识符和版本号添加项目需要包含的任何支持库功能。对于 SimpleFragments 应用程序，我们添加了 support-v4、appcompat-v7 和 design 支持库包，每个都指定了版本 23.0.0，如下所示：

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile "com.android.support:support-v4:23.0.0"
    compile "com.android.support:appcompat-v7:23.0.0"
    compile "com.android.support:design:23.0.0"
}
```

4. 开始使用可用于你项目的其他支持 API。例如，要创建扩展 FragmentActivity 的类，你需要导入 android.support.v4.app.FragmentActivity。

### 注意

Android Support Library 包使用的 API 与 Android SDK 后续版本中的 API 之间存在一些差异。但是，有些类被重命名以避免名称冲突，并且并非所有类和功能目前都已纳入 Android Support Library 包。

### 使用 Fragment 的其他方式

Fragment 非常适合创建可重用的界面组件，但在应用程序中使用 Fragment 还有其他方式。除了在 Fragment 中嵌套 Fragment 之外，你还可以创建没有用户界面的可重用行为组件。

### 没有用户界面的行为 Fragment

Fragment 不仅用于将用户界面组件与 Activity 解耦。你可能还希望将应用程序行为（例如后台处理）解耦为可重用的 Fragment。与提供资源 ID 不同，你只需在添加或替换 Fragment 时提供一个唯一的字符串标记。因为你没有将特定 View 添加到布局中，所以永远不会调用 onCreateView() 方法。
只需确保使用 findFragmentByTag() 从 Activity 中检索此行为 Fragment。

### 探索嵌套 Fragment

Android 4.2（API Level 17）引入了在 Fragment 中嵌套 Fragment 的功能。嵌套 Fragment 也已添加到 Android Support Library 中，使此 API 功能可用于 Android 1.6（API Level 4）及更高版本。要在另一个 Fragment 中添加 Fragment，你必须调用 Fragment 方法 getChildFragmentManager()，它返回一个 FragmentManager。获得 FragmentManager 后，你可以通过调用 beginTransaction() 启动 FragmentTransaction，然后调用 add() 方法，包括要添加的 Fragment 及其布局，接着调用 commit() 方法。你甚至可以从子 Fragment 内部使用 getParentFragment() 方法获取父 Fragment 以进行操作。

这为创建动态且可重用的嵌套组件打开了许多可能性。一些示例包括：在选项卡 Fragment 中嵌套选项卡 Fragment，使用 ViewPager 在一个 Fragment 项目/Fragment 详情屏幕与下一个 Fragment 项目/Fragment 详情屏幕之间分页，在选项卡 Fragment 中使用 ViewPager 分页 Fragment，或者将没有 UI 的行为 Fragment 嵌套在带有 UI 的 Fragment 中，以及许多其他嵌套可能性。

### 总结

Fragment 被引入 Android SDK，以帮助解决应用程序开发者现在和未来需要面向的不同类型的设备屏幕。Fragment 只是一个自包含的用户界面或行为，具有自己的生命周期，可以独立于特定的 Activity 类。Fragment 必须托管在 Activity 类中，但它们在将屏幕工作流分解为可以根据设备上可用的屏幕空间以不同方式混合和匹配的组件时，为开发者提供了更大的灵活性。Fragment 在 Android 3.0 中引入，但旧版应用可以通过利用 Android Support Library 包来使用它们，该包允许面向 API Level 4（Android 1.6）及更高版本的应用程序使用这些较新的 Android SDK 添加内容。此外，带有嵌套 Fragment 的 API 在为你的应用程序创建可重用组件时提供了更大的灵活性。

### 测验问题

1. 哪个类有助于协调 Activity 及其 Fragment 组件之间的协作？
2. 用于获取有助于协调 Activity 及其 Fragment 组件之间协作的类的方法调用是什么？

