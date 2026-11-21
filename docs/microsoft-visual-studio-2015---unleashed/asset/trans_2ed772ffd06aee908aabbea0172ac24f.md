

```
{
    private Meal _mealInstance;
    public Meal MealInstance
    {
        get { return _mealInstance; }
        set { _mealInstance = value; }
    }
    public MainPage()
    {
        this.InitializeComponent();
        this.NavigationCacheMode =
            NavigationCacheMode.Disabled;
        DataContext = App.ViewModel;
    }
    private void AddButton_Click(object sender,
        RoutedEventArgs e)
    {
        Meal newMeal = new Meal();
        newMeal.Date = DateTime.Today;
        newMeal.Parties = 1;
        newMeal.TipPercent = .20;
        newMeal.SubTotal = 50.00;
        App.ViewModel.Meals.Add(newMeal);
    }
    private void ButtonDownTip_Click(object
        sender,
        RoutedEventArgs e)
    {
        this.MealInstance.TipPercent =
            this.MealInstance.TipPercent - .05;
    }
    private void ButtonUpTip_Click(object sender,
        RoutedEventArgs e)
    {
        this.MealInstance.TipPercent =
            this.MealInstance.TipPercent + .05;
    }
    private void ButtonDownParties_Click(object
        sender,
        RoutedEventArgs e)
    {
        this.MealInstance.Parties =
            this.MealInstance.Parties - 1;
    }
    private void ButtonUpParties_Click(object
        sender,
        RoutedEventArgs e)
    {
        this.MealInstance.Parties =
            this.MealInstance.Parties + 1;
    }
    private void GridViewMeals_Tapped(object
        sender,
        TappedRoutedEventArgs e)
    {
        //Cast selected item to Meal.
        Meal MealInstance =
        (Meal)GridViewMeals.SelectedItem;
        this.DetailsPaneBorder.DataContext =
        MealInstance;
    }
}
}
```

## 摘要

本章在第21章介绍的XAML和Visual Studio设计器基础概念，以及第23章介绍的Windows Store应用程序开发概念基础上，使你能够为Windows Phone编写XAML应用程序。我们讨论了Windows Phone应用程序和系统架构的各个组件，包括对“旧”Silverlight电话开发方法与新路线图的简要比较，新路线图在很大程度上依赖于WinRT XAML库。我们讨论了Windows Phone应用程序生命周期以及电话和Windows版本XAML组件之间的一些细微差别。最后，我们将本书中之前的WPF和Windows Store信息与电话信息结合起来，并将其付诸实践，构建一个完全功能的“通用应用”，该应用可以针对Windows Phone 8.1或Windows 8.1进行编译和运行。

在下一章（也是本书的最后一章）中，我们将通过讨论Cordova和针对非Windows平台的开发，将跨平台设备开发故事推向下一个阶段。

## 第25章 使用Apache Cordova编写跨平台移动应用程序

- Cordova开发基础
- 使用Cordova框架和插件
- 使用Ionic和Angular开发Cordova应用

Cordova是一组设备应用程序编程接口（API），允许你为iOS、Android和Windows构建移动应用程序。这些应用程序在设备上原生运行。但是，它们是使用网络技术超文本标记语言（HTML）、层叠样式表（CSS）和JavaScript构建的。这包括对Angular、Bootstrap和Knockout等客户端框架的支持。移动应用程序（像网站一样）通常还会调用后端服务，例如使用Web API构建的服务。Cordova允许你将网络技能应用于移动开发。（参见第17章“使用ASP.NET 5构建现代网站”、第18章“使用JavaScript和客户端框架”以及第19章“使用Web API和WCF构建和使用服务”，以了解网络技术的讨论。）

作为原生应用程序，它们可以访问原生设备的功能，例如相机、文件系统、加速度计和本地存储（以允许应用程序脱机工作）。Cordova支持用于处理设备的JavaScript编写的API。原生应用程序还意味着你可以为移动应用商店构建应用程序，从而为你的作品获利。

Cordova还解决了针对单个设备（例如iOS）构建移动应用程序，然后不得不完全重建它以支持其他设备类型（例如Android和Windows）的大问题。构建原生移动应用程序通常意味着用三种不同的语言在三个不同的平台上编写三次应用程序。这既耗时又昂贵，难以创建、维护和演进。使用Cordova，你只需编写一次，即可部署到多个平台。这大大降低了开发和维护成本。

Microsoft在Visual Studio 2015中对Cordova的支持进行了大量投资。这些工具简化了环境的设置和运行（并保持运行）。例如，Cordova需要十几个工具链依赖项来设置并开始开发。幸运的是，Visual Studio具有内置支持，可以为开发人员解决这个问题。本章将向你介绍使用Cordova和Visual Studio构建跨平台移动应用程序。

**注意**
Microsoft不仅在Visual Studio中包含Apache Cordova，还通过大量更新回馈社区，这些更新有助于所有平台上的所有开发人员。这包括安全改进、对Windows 8.1 / 10通用应用的支持以及平台特定的配置。

### Cordova开发基础

如果你是网络开发人员，你会很高兴地知道，在构建Cordova应用程序时，你的CSS、HTML和JavaScript客户端框架技能都会派上用场。这意味着你不必使用Objective C、C++、Java、Swift和C#等多种语言来构建单个应用程序。相反，你可以使用你已经熟悉的网络开发工具进行构建。

Apache Cordova是Apache软件基金会（http://www.apache.org/）的一个开源顶级项目。该基金会致力于为公共利益构建开源软件产品。他们管理该项目并确保它始终保持免费和开源。Microsoft也已成为该项目的关键贡献者。

### Cordova的工作原理

Cordova是一个在受支持的移动设备上原生运行的应用程序容器。容器包装了你使用标准HTML、CSS和JavaScript编写的网络应用程序。图25.1概述了Cordova的工作原理。

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1194_0.png)

图25.1 Cordova是网络应用程序的原生应用程序容器。它通过插件提供对原生设备功能的访问。

Cordova应用程序容器包装了占据应用程序整个屏幕的Web视图。这个Web视图使用本地操作系统的Web视图容器（iOS中的UIWebView、Android中的android.webkit.WebView以及Windows和Windows Phone中的WebView）。这些Web视图中的每一个都根据操作系统和版本提供不同的Web视图渲染引擎。这意味着构建Cordova应用程序类似于构建针对移动设备的网站。你必须考虑HTML、JavaScript和CSS中DOM实现的差异。好消息是，就像网站开发一样，你可以利用已经帮助你完成此操作的框架，例如Bootstrap、jQuery、Angular等（参见第18章）。

你的Cordova应用程序会编译为目标设备上的原生应用程序。对于iOS，这是.ipa（iPhone应用程序存档），对于Android是.apk（Android应用程序包），对于Windows是.xap（x-应用程序包）。Cordova将你的应用程序打包为原生应用程序，然后可以像任何其他原生应用程序一样安装。请记住，这个原生应用程序包装了一个Web视图，然后像托管网页一样运行你的应用程序。

Cordova提供插件，这些插件充当原生设备API，用于调用设备特定的功能，例如相机、GPS、网络和声音。这些插件用于抽象每个设备的复杂性，并充当你的应用程序和原生设备之间的接口。Cordova确保API在设备之间保持一致。这意味着你可以编写一次代码（作为JavaScript），并且由于Cordova API，它将在每个设备上工作。

Cordova框架不提供用于构建应用程序的特殊用户界面（UI）组件。相反，你得到的是浏览器的HTML呈现。但是，像网站一样，有许多工具可供你使用，以使你的UI在设备上看起来更原生。我们将在即将到来的章节中查看其中一些工具。

### Cordova应用

每天有数百个应用程序基于Cordova构建。你可以在[PhoneGap应用列表](http://phonegap.com/app/)找到示例列表。（PhoneGap是Apache Cordova的一个发行版。）

### Cordova依赖项

Cordova应用程序依赖于许多不同的技术、框架和工具。仅要开始编写代码，你通常需要花几天时间来设置环境。Cordova工具链包括Node.js、Google Chrome、Git命令行工具、Apache Ant、Java 7、Android SDK（软件开发工具包）、Apple iTunes、SQLite、WebSocket4Net等。你需要能够设置和配置此环境，以便构建、部署和运行你的应用程序。幸运的是，Visual Studio可以提供帮助。

Visual Studio 2015安装程序包括对Cordova的支持。它安装和配置开发应用程序所需的基础工具和环境集。请注意，这些Visual Studio工具也可作为单独安装程序用于Visual Studio 2013。图25.2显示了安装程序添加的许多工具。

