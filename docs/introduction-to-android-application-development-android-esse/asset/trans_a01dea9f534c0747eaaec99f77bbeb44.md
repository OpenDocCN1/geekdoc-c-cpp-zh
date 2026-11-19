

## Chapter 19: Planning the Experience

- 1. 用户、团队及其他利益相关者目标
- 2. 姓名、性别、年龄范围、职业、Android熟练程度、喜爱的应用、最常用的Android功能、对应用程序目标的态度或认知、教育、收入、婚姻状况、爱好以及角色想要或需要解决的问题
- 3. 领域建模、类建模和实体关系建模
- 4. 用户流程和屏幕地图
- 5. 草图、线框图和设计稿
- 6. UI分镜和原型设计

## Chapter 20: Delivering Quality Applications

- 1. 有多少用户安装应用程序，有多少用户首次启动应用程序，有多少用户定期使用应用程序，最流行的使用模式和趋势是什么，最不流行的使用模式和功能是什么，哪些设备最流行
- 2. 更新意味着修改Android清单版本信息并在用户设备上重新部署更新后的应用程序。升级意味着创建带有新功能的全新应用程序包，并将其作为单独的应用程序部署，用户需要选择安装，且不会替换旧应用程序。
- 3. 使用不同AVD的Android模拟器、Android Device Monitor、Pixel Perfect View中的Hierarchy Viewer、Draw Nine-Patch工具、真实设备、特定设备的技术规格
- 4. 错误
- 5. Android Studio、Android模拟器、实体设备、Android Device Monitor、adb、sqlite3、Hierarchy Viewer
- 6. 错误
- 7. 错误

## Chapter 21: Testing Your Applications

- 1. 正确
- 2. 测试应用程序集成点、测试应用程序升级、测试设备升级、测试产品国际化、测试符合性、安装测试、备份测试、性能测试、测试应用内购买、测试意外情况，以及测试以增加创建“杀手级应用”的机会
- 3. JUnit
- 4. 测试
- 5. 错误
- 6. TouchUtils

## Chapter 22: Distributing Your Applications

- 1. ProGuard
- 2. 错误
- 3. Google Analytics SDK v4 for Android
- 4. versionName用于向用户显示应用程序版本信息，而versionCode是Google Play内部用于处理应用程序升级的整数。
- 5. 正确
- 6. 错误
- 7. 一个Google Payments商户账户

## Appendix A: Tips and Tricks: Android Studio

- 1. 正确
- 2. Windows上的Ctrl+Shift+F12，Mac上的Command+Shift+F12
- 3. 打开两个源文件窗口时，右键单击源文件的标签并选择“移至右侧”或“移至下方”。
- 4. 错误
- 5. Windows上的Ctrl+Alt+L，Mac上的Command+Alt+L
- 6. Windows上的Ctrl+Alt+V，Mac上的Command+Alt+V
- 7. Alt+Enter

## Appendix B: Quick-Start: Android Emulator

- 1. F8
- 2. Ctrl+F11/Ctrl+F12
- 3. F6
- 4. onPause()和onStop()
- 5. hw.gpu.enabled
- 6. telnet localhost <port>
- 7. geo fix <longitude> <latitude> [<altitude>]

## Appendix C: Quick-Start: Android Device Monitor

- 1. tools/
- 2. 正确
- 3. 附加和调试应用程序、监控线程、监控堆、停止进程、强制垃圾回收
- 4. TrafficStats
- 5. 错误

## Appendix D: Mastery: Android SDK Tools

- 1. 正确
- 2. platform-tools/
- 3. 设计视图、文本视图
- 4. Hierarchy Viewer

## Appendix E: Quick-Start: Gradle Build System

- 1. 错误
- 2. 错误
- 3. settings.gradle文件用于定义应用程序模块的包含。
- 4. Gradle wrapper确保您始终能够构建应用程序。
- 5. 应用程序模块build.gradle文件中的android元素

## Index

### A

- AbsoluteLayout，避免使用，322
- 操作按钮
  - 添加到ActionBar，252-253
  - 悬浮操作按钮，256-257, 275-276
- ActionBar类
  - 操作溢出，253-255
  - 添加操作按钮，252-253
  - 添加进度指示器，170-171
  - 兼容性，255
  - 悬浮操作按钮，256-257, 275-276
  - 组织应用程序导航，90
  - 概述，251-252
  - 工具栏作为操作栏，255-256
- 操作
  - 操作栏兼容性，255
  - 操作栏，251-252
  - 操作按钮，252-253
  - 操作溢出，253-255
  - 向应用程序添加主要操作，297-301
  - 悬浮操作按钮，256-257, 275-276
  - 菜单，251
  - 源自应用程序内容区域，257-258
  - 概述，251
  - Toolbar作为操作栏，255-256
- <activity-alias>标记，109
- 活动栏，171
- 活动圆圈，171
- Activity类
  - 添加到新项目，59-61
  - 附加/分离片段，216-217
  - 自定义返回栈，241
  - 定义，77
  - 定义用于托管Fragment组件，227-228
  - 用于组织信息和响应用户事件的对话框，260
  - 使用指示器控件显示，168-169
  - 在Fragment生命周期中，214-215
  - 片段和，213
  - 处理配置更改，335
  - 以编程方式实例化LinearLayout，181-182
  - 启动属于另一个活动的活动，89
  - 按类名启动，88
  - 使用意图管理转换，87-89
  - 组织应用程序导航，90
  - 使用片段组织，85-87
  - 执行应用程序任务，80-85
  - 供单个活动使用的私有偏好设置，346
  - 在清单文件中注册，103-105
  - 供多个活动使用的共享偏好设置，346-347
- <activity>标记，在清单文件中注册活动，103
- 应用程序分发中的广告收入，502
- Adapter类，将数据集绑定到RecyclerView，293-296
- AdapterView控件
  - ArrayAdapter控件，204-205
  - CursorAdapter控件，205-206
  - 数据驱动容器，204
  - ListView控件，206-208
  - ScrollView控件，208-209
- ADB (Android Debug Bridge)，591
- addCard()，将卡片添加到数据库，386-387
- Adobe AIR，对Android平台的支持，24
- ADT (Android Developer Tools)插件，18
- 预先编译(AOT)，21
- AlertDialog，257
- 别名，活动，109
- 分配跟踪器，在Device Monitor中，573-574
- 替代资源。另请参阅资源
  - 创建，325-326
  - 最大化应用程序兼容性，321
  - 组织，334-335
  - 使用限定符组织，326-331
  - 提供不同屏幕方向的资源，331-333
  - 包含的原因，324-325
  - 针对平板设备，336
  - 使用，115-116
- Amazon Appstore，20, 456
- Amazon Fire OS，26-27
- AnalogClock控件，175
- 分析测试结果，492-493
- 祖先导航，239-241
- Android应用程序开发
  - 高质量。另请参阅高质量Android应用程序
  - 开发和设计标准。另请参阅Material design
  - 工作流。另请参阅开发工作流
- Android应用程序包(APK)
  - Google Play中的多个APK，414–415
  - Gradle中的变体，616–618
- Android Auto，将应用程序扩展到汽车，339
- Android Backup Service，458
- Android Debug Bridge (ADB)，591
- Android Developer Tools (ADT)插件，18
- Android Developers Blog，452
- Android开发流程。另请参阅开发工作流
- Android模拟器。另请参阅模拟器
- 用于过滤的Android清单，在应用程序打包中，503–504
- Android Marshmallow
  - 引入的自动备份功能，99
  - 权限级别，105–106
  - 指纹身份验证权限，108
- Android开源项目(AOSP)
  - 兼容性测试套件，339
  - Google使Android源代码可用的计划，11
- Android操作系统
  - AOSP (Android开源项目)简介，11
  - 应用程序，23–26
  - 底层架构，21–22
  - 当前关注点，15–16
  - 自定义分支，26–28
  - Google的移动优先理念，12
  - 开放手持设备联盟，12–15
  - 开发者合理的学习曲线，18
  - 安全性和权限，22–23
  - 总结、问答和参考资料，28–29
  - Android平台的独特性，16–21
- Android项目视图，与传统项目视图比较，62
- Android机器人，16–17
- Android运行时(ART)，21, 106–108
- Android SDK
  - 访问文档，40
  - Android Debug Bridge和，591
  - 代码诊断，462
  - 配置开发环境，31
  - 设计工具，458–459
  - 开发工具，464
  - Device Monitor和，567, 590–591
  - 文档，585–588
  - 下载和安装，32–33
  - 探索Android SDK管理器，43–45
  - 探索核心功能，40–42
  - 免费提供，18
  - Hierarchy Viewer，591–595
  - 简介，585
  - 布局编辑器，591–592
  - 利用Android模拟器，588–589
  - 许可协议，38–39, 449
  - logcat用于查看日志数据，589–590
  - Nine-Patch可拉伸图形，596–598
  - 其他工具，597–600
  - 偏好设置系统，345
  - 报告错误，37–38
  - 总结、问答和参考资料，600–601
  - 测试基础，477–480, 496
  - 单元测试，462–463
  - 升级，37

