

基础 Dialog 类及其所有 Dialog 子类都定义了一组 setTitle() 方法。设置标题通常有助于用户确定 Dialog 的用途。您正在实现的 Dialog 的特定类型决定了可用于设置不同 Dialog 属性的其他方法。此外，设置属性对于辅助功能也很重要，例如，将文本转换为语音。

## 显示 Dialog

您可以通过在有效的 DialogFragment 对象标识符上调用 DialogFragment 类的 show() 方法，在 Activity 中显示任何 Dialog。

## 关闭 Dialog

大多数类型的对话框都有自动关闭的情况。但是，如果您想强制关闭 Dialog，只需在 Dialog 标识符上调用 dismiss() 方法即可。

以下是一个名为 SimpleFragDialogActivity 的简单类示例，它说明了如何实现一个带有 Dialog 控件的简单 DialogFragment，当名为 Button_AlertDialog（在布局资源中定义）的 Button 被点击时启动：

```java
public class SimpleFragDialogActivity extends Activity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
        // Handle Alert Dialog Button
        Button launchAlertDialog = (Button) findViewById(
            R.id.Button_AlertDialog);
        launchAlertDialog.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                DialogFragment newFragment =
                    AlertDialogFragment.newInstance();
                showDialogFragment(newFragment);
            }
        });
    }

    public static class AlertDialogFragment extends DialogFragment {
        public static AlertDialogFragment newInstance() {
            AlertDialogFragment newInstance = new AlertDialogFragment();
            return newInstance;
        }

        @Override
        public Dialog onCreateDialog(Bundle savedInstanceState) {

            AlertDialog.Builder alertDialog =
                    new AlertDialog.Builder(getActivity());

            alertDialog.setTitle("Alert Dialog");
            alertDialog.setMessage("You have been alerted.");
            alertDialog.setIcon(android.R.drawable.btn_star);
            alertDialog.setPositiveButton(android.R.string.ok,
                    new DialogInterface.OnClickListener() {
                        @Override
                        public void onClick(DialogInterface dialog, int which) {
                            Toast.makeText(getActivity(),
                                    "Clicked OK!", Toast.LENGTH_SHORT).show();
                            return;
                        }
                    });
            return alertDialog.create();
        }
    }

    void showDialogFragment(DialogFragment newFragment) {
        newFragment.show(getFragmentManager(), null);
    }
}
```

此 AlertDialog 的完整实现，以及许多其他类型的对话框，可以在书籍网站提供的示例代码中找到。

## 使用自定义 Dialog

当 Dialog 类型不完全符合您的目的时，您可以创建自定义 Dialog。创建自定义 Dialog 的一种简单方法是从 AlertDialog 开始，并使用 AlertDialog.Builder 类来覆盖其默认布局。以这种方式创建自定义 Dialog 时，必须执行以下步骤：

- 1. 设计一个自定义布局资源以在 AlertDialog 中显示。
- 2. 在 Activity 或 Fragment 中定义自定义 Dialog 标识符。
- 3. 使用 LayoutInflater 为 Dialog 填充自定义布局资源。
- 4. 使用 show() 方法启动 Dialog。

图 10.17（右下角）显示了一个自定义 Dialog 实现，它接受两个 EditText 控件中的值，并在单击 OK 时显示两个输入值是否相等。

## 使用支持包 Dialog Fragment

之前的示例仅适用于运行 Android 3.0（API 级别 11）或更高版本的设备。如果您希望 DialogFragment 实现能在运行旧版 Android 的设备上工作，则必须对代码进行一些小更改。这样做将使您的 DialogFragment 能够在一直到 Android 1.6（API 级别 4）的设备上工作。

> **提示**
>
> 本节中提供的许多代码示例均摘录自 SupportFragmentDialog 应用程序。SupportFragDialog 应用程序的源代码可在书籍网站上供下载。

让我们快速看一个如何实现简单 AlertDialog 的示例。首先，导入 Support Library 中的 DialogFragment 类的支持版本（android.support.v4.app.DialogFragment）。然后，与之前一样，您需要实现自己的 DialogFragment 类。该类只需能够返回完全配置的对象实例，并需要实现 onCreateDialog 方法，该方法返回完全配置的 AlertDialog，与使用旧方法时类似。以下代码是管理 AlertDialog 的简单 DialogFragment 的完整实现：

```java
public class MyAlertDialogFragment extends DialogFragment {

    public static MyAlertDialogFragment
    newInstance(String fragmentNumber) {
        MyAlertDialogFragment newInstance = new MyAlertDialogFragment();
        Bundle args = new Bundle();
        args.putString("fragnum", fragmentNumber);
        newInstance.setArguments(args);
        return newInstance;
    }

    @Override
    public Dialog onCreateDialog(Bundle savedInstanceState) {
        final String fragNum = getArguments().getString("fragnum");
        AlertDialog.Builder alertDialog = new AlertDialog.Builder(
                getActivity());
        alertDialog.setTitle("Alert Dialog");
        alertDialog.setMessage("This alert brought to you by "
                + fragNum + ".");
        alertDialog.setIcon(android.R.drawable.btn_star);
        alertDialog.setPositiveButton(android.R.string.ok,
                new DialogInterface.OnClickListener() {
                    @Override
                    public void onClick(DialogInterface dialog, int which) {
                        ((SimpleFragDialogActivity) getActivity())
                                .doPositiveClick(fragNum);
                        return;
                    }
                });
        return alertDialog.create();
    }
}
```

现在您已定义 DialogFragment，可以在 Activity 中像使用任何 Fragment 一样使用它——但这次，您必须通过调用 getSupportFragmentManager() 方法来使用 FragmentManager 类的支持版本。

在您的 Activity 中，为了使此实现正常工作，需要导入两个支持类：android.support.v4.app.DialogFragment 和 android.support.v7.app.AppCompatActivity。请确保将 Activity 类从 AppCompatActivity 扩展，而不是像之前的示例中那样从 Activity 扩展，否则您的代码将无法工作。AppCompatActivity 类是一个特殊类，它使支持包中的 Fragment 可用。

以下名为 SupportFragDialogActivity 的 AppCompatActivity 类具有一个布局资源，其中包含两个按钮控件，每个按钮都会触发生成并显示 MyAlertDialogFragment 的新实例。DialogFragment 的 show() 方法用于显示 Dialog，将 Fragment 添加到 FragmentManager 的支持版本，并传入少量信息以配置 DialogFragment 及其内部 AlertDialog 的特定实例，如下所示：

```java
public class SupportFragDialogActivity extends FragmentActivity {
    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);

        // Handle Alert Dialog Button
        Button launchAlertDialog = (Button) findViewById(
                R.id.Button_AlertDialog);
        launchAlertDialog.setOnClickListener(new View.OnClickListener() {
            public void onClick(View v) {
                String strFragmentNumber = "Fragment Instance One";
                DialogFragment newFragment = MyAlertDialogFragment
                        .newInstance(strFragmentNumber);
                showDialogFragment(newFragment, strFragmentNumber);
            }
        });

        // Handle Alert Dialog 2 Button
        Button launchAlertDialog2 = (Button) findViewById(
                R.id.Button_AlertDialog2);
        launchAlertDialog2.setOnClickListener(new View.OnClickListener() {
            public void onClick(View v) {
                String strFragmentNumber = "Fragment Instance Two";
                DialogFragment newFragment = MyAlertDialogFragment
                        .newInstance(strFragmentNumber);
                showDialogFragment(newFragment, strFragmentNumber);
            }
        });
    }

    void showDialogFragment(DialogFragment newFragment,
            String strFragmentNumber) {
        newFragment.show(getSupportFragmentManager(), strFragmentNumber);
    }
}
```

