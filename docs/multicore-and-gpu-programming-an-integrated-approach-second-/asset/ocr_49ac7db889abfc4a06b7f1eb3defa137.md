+   • **Signal processing**: many signal processing algorithms are formulated as pipelines. For example, a fast Fourier transform (FFT)-based filter may be designed around three stages executed in sequence: FFT transform, FFT coefficient manipulation, and inverse FFT transform.

+   • **Graphics rendering**: contemporary GPUs have graphics or rendering pipelines that receive as input 3D vertices and produce as output 2D raster images. The pipeline stages include lighting and shading, clipping, projection transformation, texturing, etc.

+   • **Shell programming**: *nix provides the capability to feed the console output of one command at the console input of another, thus forming a command pipeline. This seemingly unsophisticated technique can make the simple *nix command-line tools perform highly complex tasks. For example, the following three-stage pipeline lists the commands executed by user guest, with superuser privileges. This could be used by a system administrator to detect hacking attempts:

```
$ sudo grep sudo /var/log/auth.log | grep guest | awk -F ":" '{print $4}'
```

The first stage in the pipeline filters lines containing the word `sudo` in the `/var/log/auth.log` log file. The next stage limits the output of the first stage to the lines containing the word `guest`. Finally the third stage parses the lines output from the second stage to produce the commands used by user `guest`.

Pipeline stages perform a variation of the following pseudocode, where sending and receiving operations are usually `synchronous` and concurrent in order to reduce any CPU idle times:

```
initial tate();
while ( moredata ) {
    readdataFromPreviousStage();
    process();
    senddataToNextStage();
}
```

But what exactly is the benefit of arranging for a computation to take place as a sequence of communicating discrete stages? It turns out there is no benefit unless the stages can run concurrently, operating on different data items at a time. But even then, care must be taken to ensure that the stages' durations are very close or identical; the slowest (longest duration) stage dictates the speed of the pipeline.

A simple example followed by its analysis can shed light on pipeline behavior. Let us assume that we have five stages, arranged in a linear pipeline. Each stage gets its next input as soon as it has sent its output to the next stage. For simplicity we will assume that the communication costs are negligible. Then the processing of four data items might resemble the Gantt chart of Fig. 2.11.

It is immediately obvious from Fig. 2.11, that the longest-lasting stage (stage 3) dictates the rate at which the pipeline can process data.