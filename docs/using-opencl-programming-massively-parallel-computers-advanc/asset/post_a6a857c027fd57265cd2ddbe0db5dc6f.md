
```cpp
void GeneticAlgorithm::iterate() {
    cl::Buffer tmp;
    newGenerationFunc(population_dev, population_new_dev, pop_size, random_seed);
    random_seed = random_seed + pop_size;
    countFitnessFunc(population_new_dev, pop_size);
    sumFitness = -1;
    // we reuse buffers, so we do not need any unnecessary memory transfers
    tmp = population_new_dev;
    population_new_dev = population_dev;
    population_dev = tmp;
}
```

Listing 3.125: The function that generates a new population and executes everything inside the GA loop. The host code.

The next step is to enqueue the countFitness kernel. This is also done using the kernel functor, so it takes only one line instead of three. The functors are not present in C API, so they are introduced here as specific to OpenCL C++ API. Remember that the functor must be initialized with the proper NDRanges. The kernel countFitness calculates the fitness of every specimen in the new population. Note that in this stage, the variable sumFitness is set to -1, which means the joint fitness of all the specimens from the population is yet to be computed.

The last step is to swap the old population (previous generation) with the new population. This is done in lines marked by 8...10. Note that there are no memory transfers involved. The only thing that happens here is switching the handlers to memory objects. This is very efficient, even for enormously big populations.

## Summation of Fitnesses

The summary fitness and finding the best specimen kernel are invoked from the method summaryFitnessCalculation which can be seen in listing 3.126. This function checks if it is necessary to calculate the summary fitness again before invoking the kernel (see line 3 of discussed listing). Only when the fitness must be updated, it enqueues the countSummaryFitnessSP kernel, which calculates the sum of fitnesses for all individuals and also finds the best specimen (line 11). Note that this kernel is not enqueued using a functor. It is enqueued in the usual way – by setting arguments and using the cl::CommandQueue::enqueueNDRangeKernel. This is because the kernel uses local memory. The functors do not support setting the parameters for the kernel that determine the size of the local memory buffers. Setting arguments that cannot be passed to the kernel functor can be seen in lines 9 and 10 of this listing.

After the calculation is finished, the summaryFitnessCalculation method reads the results buffer and saves it into host memory; this operation can be seen in line 14 of the discussed listing. This method is blocking, so it is also one of the very few synchronization points in this application. The method that obtains the summary fitness can be seen in lines 18...21 of listing 3.126. This method is called getSummaryFitness. The rest of the application that uses the GeneticAlgorithm class treats this function as an interface for obtaining statistical data about population.

```cpp
void GeneticAlgorithm::summaryFitnessCalculation(cl::Buffer &pop) {
    size_t wgs;
    if (sumfitness < 0) {
        wgs = countSummaryFitnessP.getWorkGroupInfo<CL_KERNEL_WORK_GROUP_SIZE> (
        queue.getInfo<CL_QUEUE_DEVICE> ());
        countSummaryFitnessP.setArg(0, pop);
        countSummaryFitnessP.setArg(1, current_best_dev);
        countSummaryFitnessP.setArg(2, sumfitness_dev);
        countSummaryFitnessP.setArg(3, pop_size);
        countSummaryFitnessP.setArg(4, sizeof(cl_float) * wgs, NULL); // this is the
    }
    countSummaryFitnessP.setArg(5, sizeof(cl_float) * wgs, NULL);
    queue.enqueueNDRangeKernel(countSummaryFitnessP, cl::NullRange,
    cl::NDRange(wgs), cl::NDRange(wgs));
    queue.enqueueReadBuffer(sumfitness_dev, CL_TRUE, 0, sizeof(cl_float),
    &sumfitness);
    }
}
float GeneticAlgorithm::getSummaryFitness() {
    summaryFitnessCalculation(population_dev);
    return sumfitness;
}
```

Listing 3.126: Finding the best specimen and calculating the summary fitness for the current population. The host code.

## 3.5.8. Summary

The example presented shows some of the OpenCL C++ API features that are not present in the C version of the specification, especially cl::KernelFunctor, which allows for a convenient kernel enqueue. Also presented was usage of the build parameters for an OpenCL program. The example can easily be extended or incorporated into some bigger application.

Note that the synchronization functions are completely avoided. This is considered a good practice in this kind of application.

The parallel genetic algorithm turns out to be as compact as the classical Goldberg's version.

The fully functional version of this example is available on the attached disk.

## 3.5.9. Experiment Results

In order to check the performance of the parallel genetic algorithm implemented in OpenCL, some experiments have been performed.

The first one was to check if it really finds the best or close-to-best solution.

The algorithm was executed for a different size of the population and for a constant iteration count. The iteration count was fixed at the value of 60. The size of the population was increasing from 2 to 256 with step of 2. The results are shown in figure 3.21. This figure shows the fitness value of the best specimen in function of population size.

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_255_0.png)

Figure 3.21: The fitness values of the best specimen for different population sizes.

The value of 1 is the maximum that the fitness function can reach. The fitness value grows fast when increasing the population size and after reaching a population size 70, it is slowing down to reach almost constant optimal value at the population size of 200.

This shows that when increasing the number of specimens, the solution quality is also growing. Note that for a OneMax problem, it is sufficient to use a population size 200 and 60 iterations to find the best possible solution. It is a very simple function, so it can reach optimum. In real-world applications, a situation where the GA finds an optimal solution is not always the case.

The next step was to compare the performance of different hardware and software configurations. The first objective was to check if the size of the NDRange impacts the computation time linearly or not. The experiment was performed for big populations where the computation time was significant. It was also an experiment in which population size was increasing with constant iteration count. The population size increased from 8 to 4096 with a step of 8. The experiment was performed on a GeForce GTS 250 GPU. It appeared that the computation time was taking various values, depending on the size of the problem, but it wasn't linear. The interesting part of this experiment is depicted in figure 3.22.

Note that the computation times were oscillating between about 0.04 and 0.18 when the population size was increasing. Another interesting fact is that the peaks of good performance were in constant distances. It was visible for the

![](img/29e9ab271849ab0a4bf7e849ca8bc15f_256_0.png)

Figure 3.22: Anomalies concerning the computation time for different problem sizes.

whole results set; in the figure, which shows only part of the experiment results, it can also be observed. The peak performances for population sizes of 3904, 3936, 3968, 4000, ... It can easily be calculated that it is always 32. This is because of the internal construction of the GPU. The work-items are grouped together, and using only some part of the group is computationally very expensive.

The last experiment was to actually compare different hardware and platforms. The experiment took into account that the size of the population must be a multiple of 32. The experiment was performed 5 times for every population size, and the minimal execution times are shown in figure 3.23.

Note that OpenCL scales very well – on every CPU implementation, execution time grew linearly. On the GPU, the computation time contains some constant factor (because of the queue latencies). The algorithm running on the GPU eventually reaches and outperforms that of the CPU. Note that on the Tesla GPU, the computation times were periodically increasing and decreasing. This is because this processor is intended to be used in computationally very intensive calculations. The high and low performance is due to the fact that different processing units are turned on and some of them are not fully populated by work-items. This case is similar to the one shown in figure 3.22, but on a larger scale.

The experiment can be extended by the reader to use a profiler from OpenCL. The system timer was used here intentionally – it does not add any code to the genetic algorithm implementation, so it is as simple as possible. The differences between the system timer and the profiler are so small that it is not necessary to use it in this example. Please refer to section 2.8.4 for more details.
