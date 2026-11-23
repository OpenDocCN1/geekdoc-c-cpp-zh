

当你使用此 Intent 启动 Activity 时，Android 将在运行时将其解析为最适合在指定数据类型上执行所需操作的 Activity 类。这意味着你可以创建使用其他应用程序功能的项目，而无需事先确切知道你正在从哪个应用程序借用功能。

例如，要让用户从你的应用程序拨打电话，你可以实现一个新拨号器，或者你可以使用一个隐式 Intent，请求对电话号码（表示为 URI）执行操作（拨号），如清单 5-2 所示。

![](img/5eb9f29342b60beb1c2227e9ed685767_173_0.png)

### 清单 5-2：隐式启动 Activity

```
if (somethingWeird && itDontLookGood) {
    Intent intent = new Intent(Intent.ACTION_DIAL, Uri.parse("tel:555-2368"));
    startActivity(intent);
}
```

Android 解析此 Intent 并启动一个提供对电话号码执行拨号操作的 Activity——在此例中即拨号器 Activity。

在多个 Activity 能够执行给定操作的情况下，用户会看到一个选择。Intent 解析的完整过程将在本章后面描述。

各种原生应用程序提供 Activity 来处理对特定数据执行的操作。第三方应用程序（包括你自己的应用程序）可以注册以支持新操作，或提供原生操作的替代提供程序。你将在本章后面了解一些原生操作，以及如何注册你自己的 Activity 来支持它们。

## 从 Activity 返回结果

通过 startActivity 启动的 Activity 与其父 Activity 独立，在关闭时不会提供任何反馈。

或者，你可以启动一个子 Activity，它与其父 Activity 天然相连。子 Activity 在关闭时会在其父 Activity 中触发一个事件处理程序。子 Activity 非常适合一种 Activity 为另一个 Activity 提供数据输入（例如，用户从列表中选择一个项目）的情况。

子 Activity 实际上只是以不同方式打开的 Activity。因此，它们必须在应用程序清单中注册——事实上，任何在清单中注册的 Activity（包括系统或第三方应用程序的 Activity）都可以作为子 Activity 打开。

## 启动子 Activity

startActivityForResult 方法与 startActivity 工作方式非常相似，但有一个重要区别。除了用于确定要启动哪个 Activity 的显式或隐式 Intent 之外，你还要传入一个请求代码。此值稍后将用于唯一标识已返回结果的子 Activity。

启动子 Activity 的骨架代码如清单 5-3 所示。

### 清单 5-3：为结果启动 Activity

```
private static final int SHOW_SUB_ACTIVITY = 1;
Intent intent = new Intent(this, MyOtherActivity.class);
startActivityForResult(intent, SHOW_SUB_ACTIVITY);
```

与常规 Activity 类似，子 Activity 可以隐式或显式启动。清单 5-4 使用隐式 Intent 启动一个新子 Activity 来选择联系人。

### 清单 5-4：隐式为结果启动 Activity

```
private static final int PICK_CONTACT_SUB_ACTIVITY = 2;
Uri uri = Uri.parse("content://contacts/people");
Intent intent = new Intent(Intent.ACTION_PICK, uri);
startActivityForResult(intent, PICK_CONTACT_SUB_ACTIVITY);
```

## 返回结果

当你的子 Activity 准备返回时，在 finish 之前调用 setResult 以向调用 Activity 返回结果。

setResult 方法接受两个参数：结果代码和结果本身，表示为 Intent。

结果代码是运行子 Activity 的“结果”——通常是 Activity.RESULT_OK 或 Activity.RESULT_CANCELED。在某些情况下，你可能希望使用自己的响应代码来处理应用程序特定的选择；setResult 支持任何整数值。

作为结果返回的 Intent 通常包括指向内容片段（例如所选联系人、电话号码或媒体文件）的 URI，以及一组用于返回其他信息的 extras。

### 清单 5-5：创建新的 Shared Preferences

```
Button okButton = (Button) findViewById(R.id.ok_button);
okButton.setOnClickListener(new View.OnClickListener() {
public void onClick(View view) {
Uri data = Uri.parse("content://horses/" + selected_horse_id);
Intent result = new Intent(null, data);
result.putExtras(IS_INPUT_CORRECT, inputCorrect);
result.putExtra(SELECTED_PISTOL, selectedPistol);
setResult(RESULT_OK, result);
finish();
});
});

Button cancelButton = (Button) findViewById(R.id.cancel_button);
cancelButton.setOnClickListener(new View.OnClickListener() {
    public void onClick(View view) {
        setResult(RESULT_CANCELED, null);
        finish();
    }
});
});
```

如果 Activity 是由用户按下硬件返回键关闭的，或者在先前调用 setResult 之前调用了 finish，则结果代码将设置为 RESULT_CANCELED，结果 Intent 将设置为 null。

## 处理子 Activity 结果

当子 Activity 关闭时，onActivityResult 事件处理程序会在调用 Activity 中触发。重写此方法以处理由子 Activity 返回的结果。

onActivityResult 处理程序接收多个参数：

- 请求代码 用于启动返回的子 Activity 的请求代码。
- 结果代码 子 Activity 设置的结果代码，用于指示其结果。它可以是任何整数值，但通常是 Activity.RESULT_OK 或 Activity.RESULT_CANCELED。

> 如果子 Activity 异常关闭，或在关闭前未指定结果代码，则结果代码为 Activity.RESULT_CANCELED。

- 数据 用于封装返回数据的 Intent。取决于子 Activity 的用途，它可能包含表示所选内容片段的 URI。或者，此外，子 Activity 可以使用 Intent extras Bundle 以原始值形式返回其他信息。

在 Activity 中实现 onActivityResult 事件处理程序的骨架代码如清单 5-6 所示。

### 清单 5-6：实现 OnActivityResult 处理程序

```
private static final int SHOW_SUB_ACTIVITY_ONE = 1;
private static final int SHOW_SUB_ACTIVITY_TWO = 2;

@Override
public void onActivityResult(int requestCode,
int resultCode,
Intent data) {
super.onActivityResult(requestCode, resultCode, data);
switch(requestCode) {
case (SHOW_SUB_ACTIVITY_ONE) : {
if (resultCode == Activity.RESULT_OK) {
Uri horse = data.getData();
boolean inputCorrect = data.getBooleanExtra(IS_INPUT_CORRECT, false);
String selectedPistol = data.getStringExtra(SELECTED_PISTOL);
}
break;
}
case (SHOW_SUB_ACTIVITY_TWO) : {
if (resultCode == Activity.RESULT_OK) {
// TODO: Handle OK click.
}
break;
}
}
```

## 原生 Android 操作

原生 Android 应用程序也使用 Intent 来启动 Activity 和子 Activity。

下面的非详尽列表显示了 Intent 类中作为静态字符串常量可用的一些原生操作。创建隐式 Intent 时，你可以使用这些操作（称为 Activity Intent）在你自己的应用程序中启动 Activity 和子 Activity。

> 稍后你将了解 Intent 过滤器，并学习如何将你自己的 Activity 注册为这些操作的处理程序。

- > ACTION_ANSWER 打开一个处理来电的 Activity。目前这是由原生通话屏幕处理的。

- > ACTION_CALL 显示电话拨号器，并立即使用 Intent URI 中提供的号码发起呼叫。通常，如果可能，使用 ACTION_DIAL 被认为是更好的做法。

- > ACTION_DELETE 启动一个 Activity，允许你删除 Intent 数据 URI 中指定的数据。

- > ACTION_DIAL 显示一个拨号器应用程序，其中要拨打的号码已从 Intent URI 预填充。默认情况下，这是由原生 Android 电话拨号器处理的。拨号器可以标准化大多数号码架构：例如，tel:555-1234 和 tel:(212) 555 1212 都是有效号码。

- > ACTION_EDIT 请求一个可以编辑指定 Intent URI 中数据的 Activity。

