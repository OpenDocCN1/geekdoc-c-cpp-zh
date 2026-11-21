
```
comments */
comments.replace(/<!-\-.+?-->/g, '') // remove <!--- 
comments.replace(/\s*([<>}{}\[\]])\s*/g, '$1') // remove bracket
spaces.trim();

this.chunks++;
this.lengthOrig += data.length;
this.lengthNew += content.length;

this.push( content );
callback();
}
}
```

The transform method is called when a new chunk of data is ready. It's received as a Buffer object that's converted to a string, minified, and output using the push() method. A callback() function is called once chunk processing is complete.

The application initiates file read and write streams and instantiates a new compress object:

```
// process stream
const
readStream = createReadStream(input),
writeStream = createWriteStream(output),
compress = new Compress();

console.log(`processing ${ input }`);
```

The incoming file read stream has .pipe() methods defined, which feed the incoming data through a series of functions that may (or may not) alter the contents. The data is piped through the compress transform before that output is piped to the writeable file. A final on('finish') event handler function executes once the stream has ended:

```
readStream.pipe(compress).pipe(writeStream).on('finish', () => {
console.log(`file size ${ compress.lengthOrig }`);
console.log(`output ${ output }`);
console.log(`chunks ${ compress.chunks }`);
console.log(`file size ${ compress.lengthNew } - saved ${ Math.round(( compress.lengthOrig - compress.lengthNew ) / compress.lengthOrig * 100 )}`);
});
```

Run the project code with an example HTML file of any size:

```
node filestream.js ./test/example.html ./test/output.html
```

![](img/d4731c5479f6bfd1ada49d65047b9e4c_232_0.png)

View the demonstration video to see the code in action.

This is a small demonstration of Node.js streams. Stream handling is a complex topic, and you may not use them often. In some cases, a module such as Express uses streaming under the hood but abstracts the complexity from you.

You should also be aware of data chunking challenges. A chunk could be any size and split the incoming data in inconvenient ways. Consider minifying this code:

```
<script type="module">
// example script
console.log('loaded');
</script>
```

Two chunks could arrive in sequence:

```
<script type="module">
```

```
// example
```

And:

```
<script>
 console.log('loaded');
</script>
```

Processing each chunk independently results in the following invalid minified script:

```
<script type="module">script console.log('loaded');</script>
```

The solution is to pre-parse each chunk and split it into whole sections that can be processed. In some cases, chunks (or parts of chunks) will be added to the start of the next chunk.

Minification is best applied to whole lines, although an extra complication occurs because <!--- --> and /* */ comments can span more than one line. Here's a possible algorithm for each incoming chunk:

- 1. Append any data saved from the previous chunk to the start of the new chunk.
- 2. Remove any whole <!--- to --> and /* to */ sections from the chunk.
- 3. Split the remaining chunk into two parts, where part2 starts with the first <!--- or /* found. If either exists, remove further content from part2 except for that symbol.

If neither is found, split at the last carriage return character. If none is found, set part1 to an empty string and part2 to the whole chunk.

If part2 becomes significantly large—perhaps more than 100,000 characters because there are no carriage returns—append part2 to part1 and set part2 to an empty string. This will ensure saved parts can't grow indefinitely.

- 4. Minify and output part1.
- 5. Save part2 (which is added to the start of the next chunk).

The process runs again for each incoming chunk.

That's your next coding challenge—if you're willing to accept it!

## Worker Threads

Chapter 9 discussed how Node.js applications run on a single thread. Assume a user could trigger a complex, ten-second JavaScript calculation in your Express application. The calculation would become a bottleneck that halted processing for all users. Your application can't handle any requests or run other functions until it completes.

## Asynchronous Calculations

Complex calculations that process data from a file or database may be less problematic, because each stage runs asynchronously as it waits for data to arrive. Processing occurs on separate iterations of the event loop.

However, long-running calculations written in JavaScript alone—such as image processing or machine-learning algorithms—will hog the current iteration of the event loop.

One solution is worker threads. These are similar to browser web workers and launch a JavaScript process on a separate thread. The main and worker thread can exchange messages to trigger or terminate processing.

## Workers and Event Loops

Workers are useful for CPU-intensive JavaScript operations, although the main Node.js event loop should still be used for asynchronous I/O activities.

The example code has a worker project that exports a diceRun() function in lib/dice.js. This throws any number of N-sided dice a number of times and records a count of the total score (which should result in a Normal distribution curve):

```
// dice throwing
export function diceRun(runs = 1, dice = 2, sides = 6) {
  const stat = [];

  while (runs > 0) {
    let sum = 0;
    for (let d = dice; d > 0; d--) {
      sum += Math.floor( Math.random() * sides ) + 1;
    }

    stat[sum] = (stat[sum] || 0) + 1;
    runs--;
  }

  return stat;
}
```

The code in index.js starts a process that runs every second and outputs a message:

```
// run process every second
const timer = setInterval(() => {
  console.log(' another process');
}, 1000);
```

Two dice are then thrown one billion times using a standard call to the diceRun() function:

```
import { diceRun } from './lib/dice.js';

// throw 2 dice 1 billion times
const
  numberOfDice = 2,
  runs = 999_999_999;

const stat1 = diceRun(runs, numberOfDice);
```

This halts the timer, because the Node.js event loop can't continue to the next iteration until the calculation completes.

The code then tries the same calculation in a new Worker. This loads a script named worker.js and passes the calculation parameters in the workerData property of an options object:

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

```
parentPort.postMessage( stat );
```

The timer isn't paused while the worker runs, because it executes on another CPU thread. In other words, the Node.js event loop continues to iterate without long delays.

Run the project code with node `index.js`.

craig@craigdev:~/apps/worker$ node index.js
another process
another process
another process
NO THREAD CALCULATION STARTED...

| (index) | Values |
|---|---|
| 2 | 27779722 |
| 3 | 55568343 |
| 4 | 83333797 |
| 5 | 111114219 |
| 6 | 138883218 |
| 7 | 166669926 |
| 8 | 138905320 |
| 9 | 111101906 |
| 10 | 83356438 |
| 11 | 55556165 |
| 12 | 27777945 |

NO THREAD CALCULATION COMPLETE

WORKER THREAD CALCULATION STARTED...
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process
another process

| (index) | Values |
|---|---|
| 2 | 27783945 |
| 3 | 55561864 |
| 4 | 83345589 |
| 5 | 111103314 |
| 6 | 138884667 |
| 7 | 166647058 |
| 8 | 138895133 |
| 9 | 111121601 |
| 10 | 83313950 |
| 11 | 55560798 |
| 12 | 27783298 |

WORKER THREAD CALCULATION COMPLETE
Worker thread exited with code 0
no thread: 16094ms
thread: 16443ms
craig@craigdev:~/apps/worker$
