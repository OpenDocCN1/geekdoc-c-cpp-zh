```
LISTING 5-5 (continued)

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

If the Activity is closed by the user pressing the hardware back key, or finish is called without a prior call to setResult, the result code will be set to RESULT_CANCELED and the result Intent set to null.

# Handling Sub-Activity Results

When a sub-Activity closes, the onActivityResult event handler is fired within the calling Activity. Override this method to handle the results returned by sub-Activities.

The onActivityResult handler receives a number of parameters:

+   Request code The request code that was used to launch the returning sub-Activity.

+   Result code The result code set by the sub-Activity to indicate its result. It can be any integer value, but typically will be either Activity.RESULT_OK or Activity.RESULT_CANCELED.

> If the sub-Activity closes abnormally, or doesn't specify a result code before it closes, the result code is Activity.RESULT_CANCELED.

+   Data An Intent used to package returned data. Depending on the purpose of the sub-Activity, it may include a URI that represents a selected piece of content. Alternately, or additionally, the sub-Activity can return extra information as primitive values using the Intent extras Bundle.

The skeleton code for implementing the onActivityResult event handler within an Activity is shown in Listing 5-6.

```
LISTING 5-6: Implementing an On Activity Result Handler

private static final int SHOW_SUB_ACTIVITY_ONE = 1;
private static final int SHOW_SUB_ACTIVITY_TWO = 2;

@Override
public void onActivityResult(int requestCode,
```