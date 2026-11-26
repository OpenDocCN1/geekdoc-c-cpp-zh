# 13.1.1 A virtual experiment

We now discuss a typical situation in which the union construct is particularly useful. We consider the on-line analysis of the results of an experiment. Often a computer is connected by means of an appropriate hardware interface to an experimental instrument collecting data. Here, we obviously limit ourselves to a simulation of an experiment and we analyze the random results that our code generates. Still, the procedure we show is the same when we want to code a real experiment.

For example, think of a detector measuring what happens to a particle traveling through a physical medium. We start from the hypothesis that one out of three possible situations occur in each one of our measurements. In the first case the particle travels the medium without creating any other particle. In this case, the variable we want to measure and analyze is the particle speed. Correspondingly, the device returns a double value. In the second case the particle strongly interacts with the medium, and generates a swarm of particles. In this case, the device cannot measure the particles velocities, but rather counts their number and returns a value of the int type. In the third case, an error occurs. This is a rare case which nevertheless might occur. The error might have several causes: the detector electrical components possibly responded too slowly, the particle interaction occurred too close to the border of the material (i.e, outside the “confidence zone”), an error occurred in the memory of the device. In these cases we only want to write an error message on screen to notify the researcher performing the experiment. This error message, i.e., a character string, is produced directly by the device. In this situation the hardware interface returns a variable of the double or int type or a series of characters. Therefore, a union is the ideal data structure to manage these different cases when calling this function.

The relevant code for this operation is easy and compact, while the overall code simulating the experiment and randomly deciding which results to return is still easy, but a bit long. Therefore, we only describe the essential features and we do not discuss it in detail.

The type of union we need is

```
union experimentData {
    double speed;
    int num;
    char *errorMessage;
};
```