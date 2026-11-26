

```csharp
if (!Callback.HasError)
{
    if (Callback.Value > 0)
    {
        DataNotShared.Visibility = Visibility.Collapsed;

        // Retrieve food log entries
        foods.Load<FoodLogEntry>(foods.
GetFoodLogEntriesQuery(Callback.Value, DateTime.Now, false).
LoadBehavior.RefreshCurrent, (Loaded) =>
{
    if (!Loaded.HasError)
    {
        FoodLogGrid.ItemsSource = Loaded.Entities;
        FoodLogGrid.Visibility =
Visibility.Visible;
    }
}), null);

        // Retrieve exercise log entries
        exercises.Load<ExerciseLogEntry>(exercises.
GetExerciseLogEntriesQuery(DateTime.Now, Callback.Value,
LoadBehavior.RefreshCurrent, (Loaded) =>
{
    if (!Loaded.HasError)
    {
        CardioLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 1);
        WeightTrainingLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 2);
        ActivityLogGrid.ItemsSource =
Loaded.Entities.Where(ev => ev.Exercise.exercise_type == 3);

        CardioLogGrid.Visibility =
Visibility.Visible;
        WeightTrainingLogGrid.Visibility =
Visibility.Visible;
        ActivityLogGrid.Visibility =
Visibility.Visible;
    }
}), null);

        // Retrieve measurement log entries
        measurements.Load<MeasurementLogEntry>(measurements.
GetMeasurementLogEntriesQuery(Callback.Value,
DateTime.Now), (Loaded) =>
{
    if (!Loaded.HasError)
    {
        MeasurementLogGrid.ItemsSource = Loaded.Entities;
        MeasurementLogGrid.Visibility =
Visibility.Visible;
    }
}), null);
    }
    else
    {
        DataNotShared.Visibility = Visibility.Visible;
        DataNotShared.Text =
String.Format("An error has occurred: {0}", Callback.Error);
    }
}
```

## 部署 FitnessTrackerPlus MySpace 应用程序

完成所有编码任务后，是时候将新应用程序部署到 MySpace 并使其可供其他人使用了。首先，需要为跨域调用方启用 Silverlight 应用程序。这使得 OpenSocial 能够正确地与 MySpace Silverlight SDK 库的一部分 HTML DOM Bridge 包装器进行通信。这要求你将 ExternalCallersFromCrossDomain 标记添加到当前的 AppManifest.xml 文件中。清单 10-3 显示了更新后的文件。这是一个非常重要的步骤；如果没有这一行，你的应用程序部署到 MySpace 后将无法正确运行。

### 清单 10-3: AppManifest.xml

```xml
<Deployment xmlns="http://schemas.microsoft.com/client/2007/deployment"
xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
ExternalCallersFromCrossDomain="ScriptableOnly">
<Deployment.Parts>
</Deployment.Parts>
</Deployment>
```

完成最后一步后，你应该重新生成 FitnessTrackerPlusMySpace 项目，登录 MySpace 开发者网站，并单击 My Apps 链接来配置新应用程序。请记住，之前你已采取初步步骤创建应用程序，并设置了一个空白的默认画布页面和个人资料页面。对于 FitnessTrackerPlus MySpace 应用程序，你希望为主应用程序画布页面和个人资料页面提供用户界面。对于此版本，由于 HOME 页面通常空间有限，你保持 HOME 页面用户界面禁用状态。从画布 Surface 选项卡开始，你只需添加 Silverlight 对象标记，并将 FitnessTrackerPlus.MySpace.xaml 文件的完整路径作为 Source 属性。现在 MySpace 对基于 Silverlight 的解决方案提供了完全支持，你不再需要依赖 IFRAME 技巧来显示插件。相反，你可以直接将 Silverlight 声明放在 HTML/JavaScript Source 区域中。以下代码应复制到“编辑应用源”链接下的画布 Surface 和个人资料 Surface 选项卡中。

```xml
<object data="data:application/x-silverlight-2," type="application/x-silverlight-2"
 width="100%" height="100%">
 <param name="source"
 value="http://www.fitnessrackerplus.com/ClientBin/FitnessTrackerPlusMySpace.xaml"/>
 <param name="minRuntimeVersion" value="4.0.41108.0" />
 <param name="autoUpgrade" value="true" />
 <param name="windowless" value="true" />
 <param name="enablehtmlaccess" value="true" />
 <param name="allowhtmlpopupwindow" value="true" />
 </object>
 <iframe id="_sl_historyFrame"
 style="visibility:hidden;height:0px;width:0px;border:0px"></iframe>
```

可以看出，这与其他任何 Silverlight 声明并没有什么不同。不要忘记将相同的代码也添加到个人资料 Surface 选项卡中。完成此操作后，为了使应用程序正常工作，你还需要执行几个最后的步骤：

- 1. 将应用程序添加到你的帐户。如果返回到 My Apps 链接，你将看到 FitnessTrackerPlus 应用程序的条目。单击该应用程序的链接，你将看到将应用程序添加到帐户的选项，如图 10-8 所示。完成此步骤后，你将看到另一个对话框。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_438_0.png)

- 2. 设置一些基本设置，例如应用程序的放置位置。由于你未启用主页支持，可以保留该选项不变，而是确保已选中“将此应用添加到我的个人资料”选项，如图 10-9 所示。你将进入该应用程序的画布页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_439_0.png)

- 3. 你将看到一个空白画布，而不是正常运行的应用程序。原因是 FitnessTrackerPlus 应用程序仍然没有权限读取显示名称字段。返回主页，单击图 10-10 所示的管理应用链接。该链接将打开另一个屏幕，你可以在其中加载已安装各应用程序的权限设置。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_439_1.png)

- 4. 找到 FitnessTrackerPlus 应用程序的设置链接并单击它以加载权限对话框。如图 10-11 所示，默认情况下，该应用程序无法访问你的个人信息和详细信息。你需要确保已选中此选项，以便应用程序可以访问显示名称属性。图 10-11 还显示了理想情况下应为 FitnessTrackerPlus 应用程序设置的权限选项。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_440_0.png)

### 图 10-11

保存这些新设置并返回应用程序的画布区域后，你应该看到食物、运动和测量日志现在正在加载中。图 10-12 显示应用程序在画布区域中已完全启用并正常运行。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_440_1.png)

### 图 10-12

该应用程序现在也应该显示在个人资料页面上。图 10-13 显示了运行 FitnessTrackerPlus 应用程序的更新后的个人资料页面。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_441_0.png)

### 图 10-13

此时，你已拥有一个可正常运行的 MySpace 应用程序。显然，还有改进的空间，但至少现在 FitnessTrackerPlus 用户可以选择在公共日记页面、他们的 MySpace 个人资料页面，甚至两者同时共享他们的信息。MySpace 对 Silverlight 应用程序的官方支持以及 MySpace Silverlight SDK 确实使你能够轻松地将社交网络组件添加到自己的 Silverlight 应用程序中。

## 摘要

尽管本章向你展示了创建基于 Silverlight 的 MySpace 应用程序的逐步过程，但我必须强调，这甚至还未触及通过 MySpace Silverlight SDK 与 OpenSocial API 组合所能提供的功能的表面。毫无疑问，你将能够为 FitnessTrackerPlus MySpace 应用程序以及你自己的 Silverlight 应用程序构思出更多引人注目的功能，这些功能可以与 MySpace 配合使用。我预期，随着时间的推移，MySpace Silverlight SDK 将走出测试版，并继续添加出色的新功能。

在本书的这个阶段，FitnessTrackerPlus 应用程序可以被视为已完成。你已为用户提供了跟踪食物、运动和测量数据的功能。你还添加了公共日记和 MySpace 应用程序等附加功能。在将所有内容打包并发布到世界之前，是时候看看你是否能想出一种方法通过此应用程序赚钱了。毕竟，托管成本并非免费，因此即使你能找到一种持平的方法，你也将比大多数初创公司领先一步。

