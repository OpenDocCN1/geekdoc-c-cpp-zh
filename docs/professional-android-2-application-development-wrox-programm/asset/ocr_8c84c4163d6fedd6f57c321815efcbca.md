Using background threads is vital for avoiding the “Force Close” dialog box described in Chapter 2. In Android, Activities that don’t respond to an input event (such as a key press) within five seconds, and Broadcast Receivers that don’t complete their onReceive handlers within 10 seconds, are considered unresponsive.

Not only do you want to avoid this scenario, you don’t want to even get close. Use background threads for all time-consuming processing, including file operations, network lookups, database transactions, and complex calculations.

# Using AsyncTask to Run Asynchronous Tasks

The AsyncTask class offers a simple, convenient mechanism for moving your time-consuming operations onto a background thread. It offers the convenience of event handlers synchronized with the GUI thread to let you update Views and other UI elements to report progress or publish results when your task is complete.

AsyncTask handles all of the thread creation, management, and synchronization, enabling you to create an asynchronous task consisting of processing to be done in the background and a UI update to be performed when processing is complete.

# Creating a new Asynchronous Task

To create a new asynchronous task you need to extend AsyncTask, as shown in the skeleton code of Listing 9-9. Your implementation should specify the classes used for input parameters on the execute method, the progress-reporting values, and the result values in the following format:

```
AsyncTask<[Input Parameter Type], [Progress Report Type], [Result Type]>
```

If you don’t need or want to take input parameters, update progress, or report a final result, simply specify void for any or all of the types required.

```
LISTING 9-9: Skeleton AsyncTask implementation using a string parameter and integer progress and result values

private class MyAsyncTask extends AsyncTask<String, Integer, Integer> {
    @Override
    protected void onProgressUpdate(Integer... progress) {
        // [...] Update progress bar, Notification, or other UI element ...
    }

    @Override
    protected void onPostExecute(Integer... result) {
        // [...] Report results via UI update, Dialog, or notification ...
    }
}

@Override
protected Integer doInBackground(String... parameter) {
    int myProgress = 0;
```