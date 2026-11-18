Table 12.4 shows the version of each browser that supports the Web Workers API.

# Table 12.4 Web Workers API Browser Availability

| Android | 2.1 |
| --- | --- |
| Chrome | 10.0+ |
| Firefox | 3.6+ |
| Internet Explorer | 10.0+ |
| iOS Safari | - |
| Opera | 10.6+ |
| Safari | 4.0+ |

Note that Safari is the only browser platform that supports shared workers, which will be covered later in this chapter. After 2.1, the Android browser removed support for workers.

# BEGINNER RECIPE:

# Creating a Web Worker

In this recipe, you will create a simple dedicated web worker to use a rudimentary method to sum a range of numbers in the background on the web worker thread. When the HTML page loads, the web worker will be started. As the web worker progresses through the number range, the worker will provide progress percentage messages back to the main script. Once the worker completes summing the numbers, the worker will send a message to the main script with the final result. A terminate button is provided so the user can terminate the worker at any moment.

The web worker as described will execute the commands in a thread that does not block the main page scripting and processing. To demonstrate, the page includes a timestamp button to log a date timestamp on the page. As the worker progresses, try clicking the date timestamp button to verify that the main page is not blocked by the activities of the web worker thread. The recipe will have two files: the HTML page in Listing 12.2 and the web worker JavaScript file in Listing 12.3.

+   1. Create the page in Listing 12.2 with the output tag, buttons, and log result section.
+   2. Add the script portion to the page, including the worker variable and startWorkerThread initialization function.
+   3. Add the terminateWorker function to terminate the web worker thread.
+   4. Add the getTimeStamp function and the window.addEventListener trigger.