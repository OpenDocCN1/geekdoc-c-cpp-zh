

```javascript
// kick off the web worker on page load
window.addEventListener('load', startWorkerThread, false);
```

```html
</script>
</head>
<body>
<p>Computing <output id="result"></output></p>
<button id="btnTimeStamp">Time Stamp</button>
<button id="btnTerminateWorker">Terminate Worker</button>
<section id="timeLog"></section>
</body>
</html>
```

When the page creates the web worker, you pass into the new instance the JavaScript filename to be executed on the new thread. In this case, the JavaScript file is named 12_3_simple_worker.js. Listing 12.3 provides the code for this file that loops through the range of numbers, adds them, and posts messages back to the main page script.

- 1. Create the JavaScript file in Listing 12.3 with the variables at the top.
- 2. Add the for loop to cycle from 1 to maxLimit, adding the numbers and sending back the percentage complete status.
- 3. Add the final postMessage to send the sum total to the main page script.

## Listing 12.3 Performing the Task in the Web Worker

```javascript
// The 12.3 js simple web worker file

// initialize our variables
var sum = 0;
var currentPercentageComplete = 0;
var maxLimit = 100000000;

// loop
for (var j=0; j<=maxLimit; j++) {

    // perform long way of summation
    sum+=j;

    // determine percentage complete
    newPercentageComplete = Math.round((j/maxLimit)*100);

    // minimize messages sent by only sending message
    // when percentage has changed
    if (newPercentageComplete > currentPercentageComplete) {
        // send message back to main page thread
        postMessage(newPercentageComplete + ' % complete');

        // update current percentage complete
        currentPercentageComplete = newPercentageComplete;
    }
}

// finally post resulting sum value to main page thread
postMessage('Sum = ' + sum);
```

When the main page is loaded in the browser, the startWorkerThread function is called by the window load event. The function adds the button listeners; creates a new Worker instance, passing in the JavaScript filename; and assigns this reference to the worker variable. After creating this instance, the script registers for the onmessage event and defines a function when the event occurs to take the data and display the message from the worker thread in the result output. When the worker thread sends a message to the main script through a postMessage, the onmessage event handler will be triggered.

When the instance of the worker is created, the script is loaded into the thread and executes automatically. In the next recipe, you will see how you can manually tell the script when to start running after creating a thread.

As the script executes in the worker thread, a total sum is calculated (albeit in a very long and arduous way for demonstration purposes) by looping through one number at a time. As the loop progresses, the script checks to see whether the percentage progress has increased. If the completion percentage has changed, then the script posts a message to the main page through the postMessage command, including the new percentage completion amount. This posted message triggers the onmessage event handler in the main page script. This main script then takes this event and accesses the data member that contains the actual text. The main script then displays the percentage complete, as shown in Figure 12.1.

If the user did want to terminate the worker thread without closing the page, the terminate worker button can be used to tell the worker to stop immediately with the terminate method.

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_337_0.png)

Figure 12.1 Sample output showing multiple timestamp displays while the worker is progressing

Web workers are considered heavy in their creation and execution. Web workers are best used when they are “long-lived” and will perform processing that should not block the interface main thread. You should consider carefully when to use a worker thread and how many threads are to be created. By definition, there is no limit on the number of web workers you can create, and web workers can even create instances of other workers. However, with each web worker created, there is significant overhead. It is best to keep your web workers to a minimum.

## INTERMEDIATE RECIPE: Adding Two-Way Communication

In the previous recipe, you learned how the main script can create a dedicated web worker and the worker can send messages back to the main script. The posting of messages is designed to be available between threads, which includes the main page thread that created the worker instance. This means the main script and the worker thread can send each other messages through the postMessage method of the Worker interface. In this recipe, the main script will send messages to the web worker, and the web worker will in turn send a confirmation of receipt of the message to the main script.

This recipe also looks at error handling for the worker at two levels: through the error event and via custom messages returned to the main script. The message that is sent through the postMessage method is in the format of a serialized object. This means you can send JSON-formatted strings to encapsulate multiple data members. In this recipe, you will use this method of sending complex data to inform the main script about the type of message being sent and the payload of the message. In addition, the onerror event handler is programmed to handle any JavaScript error as the worker script is processed. To get started with this recipe, follow these steps, which result in Listing 12.4:

- 1. Create a blank HTML file and add the body HTML from Listing 12.4, which includes the input field, button to send the message, and section to show the message returned.
- 2. Add the script section with the worker declaration and onmessage handler.
- 3. Add the onerror handler to catch any worker errors.
- 4. Add the postToWorker function to send the text input to the web worker via the postMessage method.

## Listing 12.4 Creating the Client Page

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8" />
<title>12.4 Worker Communication</title>
<script>
// create our web worker
var worker = new Worker('12_5_two_way_worker.js');

// create handler for messages from web worker
worker.onmessage = function (event) {
  // retrieve message portion of data
  var msgFromWorker = event.data;

  // check to see our type of message
  switch (msgFromWorker.msgType) {
    case 'MSG':
      // message sent from web worker - display
      var workerResponse = document.getElementById('workerResponse');
      workerResponse.innerHTML = 'Worker sent: ' + msgFromWorker.msg;
      break;

    case 'ERR':
      // error sent from web worker - alert user
      alert('Error from worker: ' + msgFromWorker.msg);
      break;
  }
}

// error handler for web worker
worker.onerror = function (error) {
  // simply alert user with error
  alert('Error from worker: ' + error.message);
}

// post the input to the web worker
function postToWorker() {
  worker.postMessage(document.getElementById('inputForWorker').value);
}

// initialize our handlers
function init() {
  var btnPostToWorker = document.getElementById('btnPostToWorker');
  btnPostToWorker.addEventListener('click', postToWorker, false);
}

window.addEventListener('load', init, false);
</script>
</head>
<body>
<p>Enter a text message for the worker thread (leave blank to have worker
return a message type of error):</p>
<input id="inputForWorker" />
<button id="btnPostToWorker">Send to Worker</button>
<section id="workerResponse"></section>
</body>
</html>
```

Like the previous recipe, you will use an external JavaScript file to hold your web worker code. Listing 12.5 contains the script for this file and can be created through the following steps. Make sure that the name of the file is the same used in the worker instantiation in your main script in Listing 12.4.

- 1. Create a blank file, and add the onmessage event handler from Listing 12.5.
- 2. Add the if condition and resulting sections to check for a valid input and send back to the main script either an error or a confirmation message.

## Listing 12.5 Adding the Web Worker

```javascript
// The 12.5 2 way Web Worker js file

// Catch messages sent to the web worker
onmessage = function(event) {
  // check for empty data and send back an error
  if (event.data == "") {
    // post message to client with error info
    postMessage({msgType:"ERR",msg:"Invalid data entry"});
  } else {
    // post message to client confirming receipt
    newMessage = "Worker received '" + event.data + "'";
    postMessage({msgType:"MSG",msg:newMessage});
  }
}
```

When the HTML page loads, the web worker is created by loading the JavaScript worker file, but notice that the web worker does not perform any actions on creation, unlike the prior recipe. The web worker will wait until any messages trigger the message handler. On the HTML page, the user is prompted to enter a text string into the input field and click the Send to Worker button. The Send to Worker button triggers a postMessage of the text string to the web worker. The web worker then checks whether this string is empty, and if so, posts a message back to the main script using a JSON string with a message type of "ERR" and an appropriate message. If the message received by the web worker is not empty, then the web worker wraps the

