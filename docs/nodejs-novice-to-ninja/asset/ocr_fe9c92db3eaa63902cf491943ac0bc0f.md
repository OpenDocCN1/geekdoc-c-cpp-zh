named worker.js and passes the calculation parameters in the workerData property of an options object:

```
import { Worker } from 'worker_threads';
const worker = new Worker('./worker.js', { workerData: { runs,
numberOfDice } });
```

Event handlers are attached to the worker object running the worker.js script so it can receive incoming results:

```
// result returned
worker.on('message', result => {
console.table(result);
});
```

... and handle errors:

```
// worker.on('error', e => {
console.log(e);
});
```

... and tidy up once processing has completed:

```
// worker complete
worker.on('exit', code => {
// tidy up
});
```

The worker.js script starts the diceRun() calculation and posts a message to the parent when it's complete—which is received by the "message" handler above:

```
// worker thread
import { workerData, parentPort } from 'worker_threads';
import { diceRun } from './lib/dice';
// start calculation
const stat = diceRun( workerData.runs, workerData.numberOfDice );
// post message to parent script
```