```
```java
public Dialog onCreateDialog(Bundle savedInstanceState) {
    final String fragNum = getArguments().getString("fragnum");
    AlertDialog.Builder alertDialog = new AlertDialog.Builder(
            getActivity());
    alertDialog.setTitle("Alert Dialog");
    alertDialog.setMessage("This alert brought to you by "
            + fragNum + );
    alertDialog.setIcon(android.R.drawable.btn_star);
    alertDialog.setPositiveButton(android.R.string.ok,
            new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialog, int which) {
            ((SimpleFragDialogActivity) getActivity())()
                    .doPositiveClick(fragNum);
            return;
            }
            });
    return alertDialog.create();
}
}
```
```

Now that you have defined your DialogFragment, you can use it within your Activity much as you would any Fragment—but this time, you must use the support version of the FragmentManager class, by calling the getSupportFragmentManager() method.

In your Activity, you need to import two support classes for this implementation to work: android.support.v4.app.DialogFragment and android.support.v7.app.AppCompatActivity. Be sure to extend your Activity class from AppCompatActivity, and not Activity as in the previous example, or your code will not work. The AppCompatActivity class is a special class that makes fragments available with the Support Package.

The following AppCompatActivity class, called SupportFragDialogActivity, has a layout resource that contains two button controls, each of which triggers a new instance of the MyAlertDialogFragment to be generated and shown. The show() method of the DialogFragment is used to display the Dialog, adding the Fragment to the support version of the FragmentManager, and passing in a little bit of information to configure the specific instance of the DialogFragment and its internal AlertDialog, as shown here: