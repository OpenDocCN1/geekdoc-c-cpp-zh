

当我们启动程序并按下 playVideo 按钮时，程序将在我们设置断点的行号处暂停。当命中断点时，它允许用户评估应用程序的当前状态。

确定哪个线程触发了断点非常简单。你可以在底部看到 self、sender 等对象，它们携带相关对象的值，我们可以展开其中一些对象以查看其状态。

单击继续按钮（最左侧的按钮）以继续运行应用程序。

当我们启动程序并按下 playVideo 按钮时，程序将在我们设置断点的行号处暂停。当命中断点时，它允许我们评估应用程序的当前状态。

确定哪个线程触发了断点非常简单。你可以在底部看到 self、sender 等对象，它们携带相关对象的值，我们可以展开其中一些对象以查看其状态。

单击继续按钮（最左侧的按钮）以继续运行应用程序。

## 断点异常

我们还有异常断点，它会导致应用程序在异常发生处暂停。选择调试导航器后，我们可以通过单击添加按钮来设置异常断点。然后必须选择添加异常断点。

## 在 iOS 应用中，我们可能会使用 Google API

在 Objective-C 中，Drive、Gmail 等一些 Google 服务拥有公共 API，用于构建允许用户与这些服务中的数据交互的应用。要使用这些服务，应用程序必须实现 OAuth 2.0 客户端流之一，以获得用户批准和提供 API 访问权限的访问令牌。

为了为已登录用户获取访问令牌，我们可以使用 Google Sign-In 库，该库实现了 OAuth 2.0 流程。

### 开始之前

我们必须先完成基本的 Google Sign-In 集成。

- 1. 确定已授予哪些范围：在调用 Google API 之前，使用 GIDGoogleUser 的 grantedScopes 属性查看已授予我们应用哪些范围。

```
NSString *driveScope = @"https://www.googleapis.com/auth/drive.readonly";

// Check if user has granted Drive scope
if (![user.grantedScopes containsObject:driveScope]) {
// request the additional drive scope
}
```

无论用户是否授权了特定范围，我们可能需要请求额外范围以支持特定交互。

- 2. 请求额外范围：如果需要请求更多范围，请使用 addScopes:presentingViewController:callback: 或 addScopes:presentingViewController:presentingWindow:callback: 方法要求用户允许我们的应用获得更多访问权限。

例如，要通过 Objective-C 请求对用户 Drive 的只读访问权限：

```
NSString *additionalScopes = @[ @"https://www.googleapis.com/auth/drive.readonly" ];
[GIDSignIn.sharedInstance
addScopes:additionalScopes
presentingViewController:self
callback: ^(GIDGoogleUser * _Nullable user,
_Nullable error) {
if (error) { return; }
if (user == nil) { return; }
// Check if the user granted access to the
scopes we requested.
});
```

- 3. 使用新令牌进行 API 调用：将 Google API 请求包装在 doWithFreshTokens: 块中，以确保它们始终拥有有效的访问令牌。

```
[user.authentication doWithFreshTokens: ^(GIDAuthentication * _Nullable authentication,
NSError * _Nullable error) {
if (error) { return; }
if (authentication == nil) { return; }

// Get an access token to attach it to a REST
or gRPC request.
NSString *accessToken = authentication.
accessToken;

// Or, get object that conforms to
GTMFetcherAuthorizationProtocol for
// use with GTMAppAuth and Google APIs client
library.
id<GTMFetcherAuthorizationProtocol> authorizer
= [authentication fetcherAuthorizer];
];
```

通过在 REST 或 gRPC 请求的标头中包含访问令牌（Authorization: Bearer ACCESS TOKEN）或使用 Google API 客户端库中的提取器授权器来调用 API。

本章介绍了 Objective-C 中的 iOS 以及使用 Google API 及其相关代码。

### 注意

- 1. Google 身份

## 参考文献

- 1. 如何在 iOS 中使用 Objective-C？ - https://intellipaat.com/blog/tutorial/ios-tutorial/objective-c/#:~:text=Objective%20C%20is%20used%20in%20functions%20%20and%20%20control%20flow%20%20constructs, 访问于 2022 年 5 月 10 日。
- 2. iOS - Objective-C - https://www.tutorialspoint.com/ios/ios_objective_c.htm, 访问于 2022 年 5 月 10 日。
- 3. 构建你的第一个 iOS 应用程序 – https://livebook.manning.com/book/objective-c-fundamentals/chapter-1/, 访问于 2022 年 5 月 10 日。
- 4. iOS – Objective-C - https://developer.mixpanel.com/docs/ios-objective-c-quickstart, 访问于 2022 年 5 月 10 日。
- 5. 如何在 Objective-C 中创建委托？ - https://stackoverflow.com/questions/6266898/how-do-i-create-delegates-in-objective-c#:~:text=To%20create%20a%20delegate%20in%20Objective-C%20you%20define,%20as%20you%20implementing%20the%20delegate%20protocol,&text=Then%20you%20%20could%20create%20an,MyClass%20alloc%20init%5D%3B%20myWebView, 访问于 2022 年 5 月 10 日。
- 6. Objective-C 委托示例 – https://eezytutorials.com/ios/objective-c/objective-c-delegation-by-example.php?Y1RG63ZBZiU, 访问于 2022 年 5 月 10 日。
- 7. iOS – UI 元素 - https://www.tutorialspoint.com/ios/ios_ui_elements.htm, 访问于 2022 年 5 月 11 日。
- 8. 介绍 Objective-C UI – https://www.swiftbysundell.com/special/introducing-objective-c-ui/, 访问于 2022 年 5 月 11 日。
- 9. 基本 UI 元素 – https://www.coursera.org/lecture/ios-app-development-basics/basic-ui-elements-zgbda, 访问于 2022 年 5 月 11 日。
- 10. iOS – 加速度计 – https://www.tutorialspoint.com/ios/ios_accelerometer.htm, 访问于 2022 年 5 月 11 日。
- 11. 使用 iOS 应用程序发送电子邮件 – https://www.javatpoint.com/sending-email-using-ios-application, 访问于 2022 年 5 月 11 日。
- 12. iOS – 访问地图 – https://www.tutorialspoint.com/ios/ios_accessing_maps.htm, 访问于 2022 年 5 月 12 日。
- 13. iOS – iAd 集成 – https://www.tutorialspoint.com/ios/ios_iad_integration.htm, 访问于 2022 年 5 月 12 日。
- 14. Auto Layout 基础 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjdpi7jy_T6AhU1RmwGHQJDDwYQFnoECCMQAQ&url=https%3A%2F%2Fguides.codepath.com%2Fios%2FAuto-Layout-Basics&usg=AOvVaw2KHy1Yb7RSSvfTGEDRTNB4, 访问于 2022 年 5 月 12 日。
- 15. 使用 Objective-C 以编程方式设置约束 – https://stackoverflow.com/questions/51989666/constraints-programmatically-with-objective-c, 访问于 2022 年 5 月 12 日。
- 16. 仅使用 Auto Layout 构建应用 – https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjbv-CIzPT6AhX6TWwGHQBAASC0FnoECCAQAQ&url=https%3A%2F%2Fwww.raywenderlich.com%2F6004856-building-an-app-with-only-code-using-auto-layout&usg=AOvVaw3nHluzcAAJD2dDvpbBeFae, 访问于 2022 年 5 月 12 日。

![](img/71198cb7d44aaff73322e67f971b537e_196_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 函数式编程

### 本章内容

- 编写方法
- 基于项目的示例

在上一章中，我们讨论了 Objective-C 中的接口和 API，在本章中，我们将介绍函数式编程。

对象-函数式编程是一种编程技术，强调对象转换，并采用面向对象和函数式的工具与理念来实现这一点。总体上创建副作用，特别是修改对象和对象引用的情况很少发生，尽可能对代码的其他部分保持透明，并且尽可能远离转换代码。

数据与行为被结合在一起，并且在可行的地方使用访问修饰符来仅启用合理的依赖。使用函数式特性以及传统上由函数式语言更频繁提供的许多特性，以尽可能避免对象和对象引用的突变，并且即使在小规模下也能轻松保持模块化，例如，将函数作为策略模式的轻量级替代品。与函数式编程典型的做法一样，软件被分为大部分没有副作用的代码和产生副作用的代码，副作用尽可能对代码的其他部分保持透明；这确保了代码的大部分不受副作用带来的不利影响，例如局部可理解性和模块化组合性。

