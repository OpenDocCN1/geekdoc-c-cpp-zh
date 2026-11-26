

- 3. 进行此更改后，不要忘记重新生成并将新版本的 web.config 文件上传到 FTP 站点。

- 4. 使用正确的连接字符串信息更新 web.config 文件后，将 FitnessTrackerPlus.mdf 文件附加到 Discount ASP.NET SQL Server 实例。得益于 Discount ASP.NET 提供的数据库管理工具，此任务变得非常简单。在包含连接屏幕信息的同一页面上，您会找到一个名为 SQL Tool Suite 的选项卡，如果您导航到此选项卡，您将看到一整套 SQL Server 数据库工具。图 12-8 和 12-9 显示了完整的工具列表，包括备份实用程序、数据库还原工具、附加数据文件和缩小数据库工具。

- 5. 您将使用附加数据文件工具来使 FitnessTrackerPlus 数据库正常工作。单击“浏览 Web 服务器查找 MDF”按钮，导航到存放 FitnessTrackerPlus.mdf 文件的 App_Data 文件夹。选择文件，然后单击“附加 MDF 文件”按钮。操作完成后，数据库将可用，您的 FitnessTrackerPlus 应用程序部署即告完成。

![](img/48bd489c833bd759ce4dd6ba5f9656fe_507_0.png)

![](img/48bd489c833bd759ce4dd6ba5f9656fe_508_0.png)

图 12-9

让数据库正常工作就这么多。在维护网站的过程中，您会发现 Discount ASP.NET 提供的许多其他数据库工具非常宝贵，尤其是 SQL Backup 实用程序。

好了，就这样——FitnessTrackerPlus 已部署并可用。现在唯一缺少的就是用户，因此您接下来需要着手的工作是宣传，开始吸引新用户访问该网站。

## 摘要

就这样！FitnessTrackerPlus 已完成并部署。在本章中，您完成了补充页面的工作，实现了密码重置机制，创建了一个可用的联系页面，并为应用程序的部署选择了共享托管提供商。这是一段漫长的旅程，但我希望您在自己的应用程序中使用 Silverlight 4 和 WCF RIA Services 时会感到更加自如。与任何应用程序一样，总有改进的空间，FitnessTrackerPlus 也不例外。毫无疑问，在下一个版本中，应用程序的其他一些领域肯定可以得到改进——例如报告、离线可用性和本地化。FitnessTrackerPlus 版本 2 的开发无疑将充满激情，并充满新的挑战。

我希望您已充分认识到 Silverlight 技术在基于 Web 的应用程序中的优势，并将使用本书中展示的一些技术来进一步增强您自己的应用程序。谁知道呢？也许您的 Silverlight 应用程序会成为下一个 MySpace、Facebook 或 Twitter。

## 索引

### A

- 关于我文本，352, 354
- 关于页面，464–465
- 访问，78
- 手风琴控件，154
- 手风琴事件处理程序，164
- AccordionItem 控件，160
- AccordionSelectionChanged 事件处理程序，165
- 账户设置，143, 158, 172
  - 业务逻辑，157, 177–178
  - 数据访问，156, 175–177
  - 数据库，156, 175
  - 用户界面，156, 172–175
  - 代码隐藏，157, 179–180
- Activator 类，288, 307
- AddUsersToRoles 方法，128
- ADO.NET，数据服务，60–70
  - HTTP 动词与，64
- AdSense (Google)，424–426
- 广告
  - 显示，433–436
  - DIV 元素，433
- 基于广告的收入生成，424
- Google AdSense，424–426
- 按点击付费，424
- AJAX，导航与，142
- Ajax 控件工具包，349
  - 下载，355
- 对齐属性，320
- Amazon
  - 云计算，482
  - S3 存储服务，482
- 公告，站点公告，142
- Announcement 类，214
- AnnouncementService，189
- App_Data 目录，485
- 区域图，322
- ASMX Web 服务，53–56
- ASP.NET
  - 身份验证服务，95
  - Discount ASP.NET，468, 480–487
  - 成员服务，95, 471
  - 密码，96
  - 用户名，95
  - 配置文件服务，471
  - 用户名，95
  - 角色服务，95, 471
  - 用户名，95
- ATOM 源窗体，65
- 属性，RIA 服务验证
  - 属性，117
- 身份验证，WCF RIA 服务，95, 116
- 身份验证服务，88
- AuthenticationService，180, 352, 353, 396
- AuthenticationService 类，114
- 自动返回 (PayPal)，449–450
- 自动建议搜索框，196, 197
- AutoCompleteBox 控件
  - 运动日志，234
  - 食物日志，196, 200, 201, 203
  - 属性，204–205
- AutoComplete_Populating 事件处理程序，219
- AutoGenerateFields 属性，111
- 自动加载，250
- Azure，482

### B

- 后退功能，框架控件，91
- 负载平衡，482
- 横幅，91
- XAML 代码，复制，145
- 条形图，323
- baseAddressPrefixFilters，60
- BasedOn 属性，206
- BasedOn 样式，469
- BasicDayButtonStyle 类，206
- 绑定，元素到元素，30–32
- 绑定属性，321
- BitmapImage 对象，304
- Blend，326
- BMI (身体质量指数)，281
  - 为测量日志计算，307–311
- BodyMassIndexCalculator 控件，308
- BodyMassIndexCalculator 对象，288
  - 数据输入屏幕，289
- BodyMassIndexParms，309
- 书签页面，466–467
- 气泡图，324
- 业务逻辑，91–92
  - 账户设置，157, 177–178
  - 仪表板，138, 170
  - 运动日志，240
  - ExerciseService 类，257–260
  - 运动摘要，318, 335–336
  - 食物日志，199, 214–217
  - 食物摘要，316, 329–331
  - 主页视图，108
  - 登录控件，97–98, 136–137
  - 主页面，104
  - 测量日志，285–286, 295–300
  - 测量摘要，319, 340–343
  - MySpace 应用程序，396, 406–411
  - 导航菜单，155, 163
  - 公共健身日志，353, 356–357, 361–364, 373–375
  - 站点公告，156, 189
  - 主题，184
  - 用户主页，153–154, 167
  - 用户注册，114
  - 用户注册系统，95
- 业务逻辑层，52

### C

- C#/VB.NET 编程，支持，1
- CalculateComplete 事件，288
- 计算器控件，测量日志，287–289
  - BMI (身体质量指数)，307–311
  - 动态创建，288
- 日历，GlobalCalendar 控件，193
- 日历控件，197, 354
- 画布控件，211
- CAPTCHA，466
  - 图像，468
  - 显示，471–472
  - 实现，473
- Captcha 控件，468
- 有氧运动，233
- 级联 ComboBox 控件，236
- CellEditingTemplate 列，220, 273, 291
- 图表，Silverlight 工具包，322–324
- 类映射，LINQ to SQL，重命名，95
- 类
  - Activator，288, 307
  - Announcements，214
  - AuthenticationService，114
  - BasicDayButtonStyle，206
  - CustomFood，231
  - DailyExerciseSummary，335
  - DailyFoodSummary，329–330
  - 数据访问，LINQ to SQL，113–114
  - DataContext，63
  - DataService，62
  - DomainService，114, 199
  - Entity，373
  - ExerciseService，240, 257–260, 260
  - FoodLogGrid，218
  - FoodService，316
  - GetDailyMeasurementSummary，340
  - Globals，59–60
  - HtmlPage，382
  - InvalidLogDateStyle，206
  - LINQ to SQL，数据访问，95
  - MeasurementService，285, 341
  - MembershipProvider，115, 122
  - ProgressBarVisibilityConverter，301
  - PublicJournalSettings，373
  - SmtpClient，471
  - ThemeSelector，39
  - User，410–411
  - UserBase，95
  - UserInformationService，471
  - UserInformationValidation，178
  - Users，214
  - UserService，95
  - ValidLogDateStyle，206
- WebClient，303
- WriteableBitmap，471–472
- 单击处理程序，164
- 云计算，482
  - Azure，482
  - Google App Engine 平台，482
- CodePlex，源代码，468
- 列图，322
- ComboBox 控件
  - 级联，236
  - 运动日志，234
  - 测量日志，282
- CommentArea 控件，376
- comment_area DIV，378
- comment_editor DIV，378
- 评论区域，创建，368–369
- 评论系统，350
  - DIV 元素，369
  - 窗体，355
- 评论，349
  - 显示，355
  - 窗体，355
  - 加载，357
- 确认密码字段，175
- confirm_password 属性，175, 177
- 联系页面，463–466, 468–473
- ContentPlaceHolder 控件，144
- 上下文菜单，右键单击，224–227
- 控件，OpenFileDialog，302
- 控件工具包，467–469
  - 新控件，193
- 控件
  - Accordion，154
  - AccordionItem，160
  - AutoCompleteBox，196, 200, 201, 203
  - BodyMassIndexCalculator，308
  - Calendar，197, 354
  - Canvas，211
  - Captcha，468
  - ComboBox，282

