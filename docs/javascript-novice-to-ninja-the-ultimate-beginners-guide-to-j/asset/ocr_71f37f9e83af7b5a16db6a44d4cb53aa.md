Firstly, we create a new file called factors.js; and save it in the same folder as
main.js. Then we remove the factorsOf() function from the main.js file and
add it into our new factors.js file. We'll be adding more to this file later, but
first we need to edit the factorize() function in the main.js file so it looks like
the following:

```
function factorize(event) {
// prevent the form from being submitted
event.preventDefault();
document.getElementById('output').innerHTML = '<p>This
↪ could take a while ...</p>';
const number = Number(form.number.value);

if(window.Worker) {
  const worker = new Worker('factors.js');
  worker.postMessage(number);
  worker.addEventListener('message', (event) => {
    document.getElementById('output').innerHTML = event.data;
  }, false);
}
}
```

We start by preventing the form from being submitted, then display a message
that says "This could take a while ...". This message is displayed until the worker
returns a result, so in the cases of small numbers, this will hardly be seen.

After checking whether web workers are supported, it adds a new web worker. It
then uses the postMessage() method to send a message to the worker, which is
the number we want to factorize. When the number has been factorized, the
worker will send a message back to say it has finished.

To deal with this, we set up an event listener that will fire when a message is
received back from the worker. The information sent from the worker is stored in
the data property of the event object, so we use innerHTML to insert the data into
the output div.

Now we go back to the factors.js file and add this event listener code to the
end of the file: