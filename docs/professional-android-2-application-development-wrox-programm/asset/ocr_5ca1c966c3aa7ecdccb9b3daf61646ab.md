# Moving the Earthquake Service to a Background Thread Using AsyncTask

The following example shows how to move the network lookup and XML processing done in the EarthquakeService onto a background thread using an AsyncTask.

+   1. Create a new AsyncTask implementation, EarthquakeLookupTask, specifying Void for the input parameters and result variable types, and quake for the progress reporting. Include stubs that override doInBackground, onProgressUpdate, and onPostExecute.

```
private class EarthquakeLookupTask extends AsyncTask<Void, Quake, Void> {
    @Override
    protected Void doInBackground(Void... params) {
        return null;
    }

    @Override
    protected void onProgressUpdate(Quake... values) {
        super.onProgressUpdate(values);
    }

    @Override
    protected void onPostExecute(Void result) {
        super.onPostExecute(result);
    }
}
```

+   2. Move all the existing code from the refreshEarthquakes method into the new doInBackground handler. Add a new call to publishProgress, passing in the most recently parsed Quake, each time a new quake is processed. When the parsing is complete, return null.

```
@Override
protected Void doInBackground(Void... params) {
    // ... existing XML parsing ...

    // Process a newly found earthquake
    addNewQuake(quake);
    publishProgress(quake);

    [ ... existing exception handling ... ]

    return null;
}
```

+   3. Update the now-empty refreshEarthquakes method. It should create and execute a new EarthquakeLookupTask. First check to see if another asynchronous task has already begun. To avoid stacking refresh requests you should begin an update only if one is not already in progress.