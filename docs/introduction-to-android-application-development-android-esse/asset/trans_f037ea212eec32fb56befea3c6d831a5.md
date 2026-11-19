

配置内容提供者涉及确定共享哪些数据子集以及访问它们所需的权限（如果有）。我们将在第17章“利用内容提供者”中开始讨论内容提供者。

> 提示 本章中提供的许多代码示例均摘自SimplePermissions应用程序。该应用程序的源代码可在本书网站上下载（http://introductiontoandroid.blogspot.com）。

## 使用权限

Android操作系统已被锁定，因此应用程序对其进程空间外操作产生不利影响的能力有限。相反，Android应用程序在其自身虚拟机的气泡中运行，拥有自己的Linux用户帐户（及相关权限）。

### 注册应用程序所需的权限

Android应用程序默认没有任何权限。相反，任何针对共享资源或特权访问的权限——无论是共享数据（例如联系人数据库），还是访问底层硬件（例如内置摄像头）——都必须在Android清单文件中明确注册。对于运行Android 6.0 API级别23（Marshmallow）之前版本的设备，这些权限在应用程序安装时授予。对于运行Android 6.0 API级别23（Marshmallow）及更高版本的设备，保护级别为PROTECTION_NORMAL的权限以及部分PROTECTION_SIGNATURE权限在安装时授予，而保护级别为PROTECTION_DANGEROUS的权限则必须在运行时请求和验证。

```
<uses-permission android:name="android.permission.READ_CONTACTS" />
<uses-permission android:name="android.permission.WRITE_CONTACTS" />
```

权限的完整列表可在android.Manifest.permission类中找到。您的应用程序清单应仅包含运行所需的权限。

> 提示 您可能会发现，在某些情况下，某些设备不强制执行权限（您可以在没有权限的情况下操作）。在这种情况下，出于两个原因，仍然明智地请求权限。首先，用户会被告知应用程序正在执行这些敏感操作；其次，该权限可能在以后的设备更新中被强制执行。还要注意，在早期SDK版本中，并非所有权限都必然在平台级别强制执行。

> > **警告**
> > 如果您提供的应用程序描述或类型未能清楚地证明所请求权限的合理性，您可能仅因请求不必要的权限而获得低评分。我们看到许多应用程序请求它们不需要或无理由请求的权限。许多意识到这一点的人将不会继续安装该应用程序。隐私对许多用户来说是一个重大问题，因此请务必尊重隐私。

### 在运行时请求权限

Android Marshmallow引入了一种新的权限模型，允许用户安装您的应用程序，并在与需要这些权限的功能交互时接受应用程序的权限。这种新的权限模型很重要，因为它减少了权限过去可能造成的摩擦，例如用户因为不接受某个特定权限而放弃安装您的应用程序。

使用Android Marshmallow权限模型，用户无需在安装前授予权限，从而可以安装并开始与您的应用程序交互。一旦用户遇到需要特定权限的功能，系统就会显示一个对话框，请求授予该权限。如果授予了权限，系统会通知应用程序，然后将权限授予用户。如果未授予权限，用户将无法访问应用程序中需要该被拒绝权限的特定功能区域。权限像往常一样在Android清单文件中使用`<uses-permission>`标签声明。您的应用程序代码用于检查是否已授予权限。这种权限模型允许用户在应用程序设置中撤销对特定权限的访问，而无需卸载您的应用程序。即使用户授予了特定权限，他或她也可以随时撤销权限，因此您的应用程序必须始终检查特定权限是否已授予，如果未授予，则请求该权限。

要在运行时请求权限，必须首先将以下依赖项添加到build.gradle应用模块文件中（我们将在附录E“快速入门：Gradle构建系统”中详细介绍Gradle和依赖项）：

```
compile 'com.android.support:support-v4:23.0.0'
compile 'com.android.support:appcompat-v7:23.0.0'
```

然后，您的Activity必须继承自AppCompatActivity并实现ActivityCompat.OnRequestPermissionsResultCallback接口，如下所示：

```
public class PermissionsActivity extends AppCompatActivity
    implements ActivityCompat.OnRequestPermissionsResultCallback {
    // Activity code here
}
```

然后，您必须检查是否已授予权限，如果未授予，则请求权限。此操作如下所示：

```
if (ActivityCompat.checkSelfPermission(this, Manifest.permission.READ_CONTACTS)
    != PackageManager.PERMISSION_GRANTED
    || ActivityCompat.checkSelfPermission(this, Manifest.permission.WRITE_CONTACTS) != PackageManager.PERMISSION_GRANTED) {
Log.i(DEBUG_TAG, "Contact permissions not granted. Requesting permissions.");
ActivityCompat.requestPermissions(PermissionsActivity.this, {
Manifest.permission.READ_CONTACTS,
Manifest.permission.WRITE_CONTACTS}, 0);
} else {
Log.i(DEBUG_TAG,
"*Contact permissions granted. Displaying contacts.*");
// Do work here
}
```

此if语句检查是否已授予READ_CONTACTS和WRITE_CONTACTS权限，如果未授予，则调用ActivityCompat的requestPermissions()方法。然后，您必须通过在Activity中重写onRequestPermissionsResult()方法来实现OnRequestPermissionsResultCallback，如下所示：

```
@Override
public void onRequestPermissionsResult(int requestCode,
@NonNull String[] permissions, @NonNull int[] grantResults) {
if (requestCode == REQUEST_CONTACTS) {
Log.i(DEBUG_TAG, "Received response for contact permissions request.");
// All Contact permissions must be checked
if (verifyPermissions(grantResults)) {
// All required permissions granted, proceed as usual
Log.i(DEBUG_TAG, "Contacts permissions were granted.");
Toast.makeText(this, "Contacts Permission Granted",
Toast.LENGTH_SHORT).show();
} else {
Log.d(DEBUG_TAG, "Contacts permissions were denied.");
Toast.makeText(this, "Contacts Permission Denied",
Toast.LENGTH_SHORT).show();
}
} else {
super.onRequestPermissionsResult(requestCode, permissions, grantResults);
}
}
```

此方法处理用户输入的结果，如果用户接受，则权限现在可供您的应用程序使用；如果用户拒绝了请求，则权限将不可用。您开发的任何需要这些被拒绝权限的功能，都将在用户选择授予相应权限之前不可用。

### 注意

Android Marshmallow引入了一项用于指纹身份验证的权限。要将此权限添加到您的应用程序清单中，请使用android.permission.USE_FINGERPRINT值。这将允许您的应用程序在具有相应硬件支持的设备上支持指纹身份验证。

### 注册应用程序强制执行的权限

应用程序还可以通过`<permission>`标签定义和强制执行自己的权限，以供其他应用程序使用。必须先描述权限，然后使用android:permission属性将其应用于特定应用程序组件（例如活动）。

### 提示

使用Java样式的作用域为应用程序权限命名以确保唯一性（例如，com.introtoandroid.media.ViewMaterial）。

权限可以在多个点强制执行：

- 启动Activity或Service时
- 访问内容提供者提供的数据时
- 在方法调用级别
- 通过Intent发送或接收广播时

权限可以有三种主要保护级别：normal、dangerous和signature。normal保护级别是应用程序内细粒度权限强制执行的良好默认值。dangerous保护级别用于高风险活动，这些活动可能会对设备产生不利影响。最后，signature保护级别允许任何使用相同证书签名的应用程序使用该组件，以实现受控的应用程序互操作性。您将在第22章“分发您的应用程序”中了解更多有关应用程序签名的信息。

权限可以分为称为权限组的类别，这些类别描述或警告特定活动为何需要权限。例如，权限可能适用于暴露敏感用户数据（例如位置和个人信息）（android.permission-group.LOCATION和android.permission-group.PERSONAL_INFO）、访问底层硬件（android.permission-group.HARDWARE_CONTROLS）或可能向用户收取费用的操作（android.permission-group.COST_MONEY）。权限组的完整列表可在Manifest.permission_group类中找到。

