# FIGURE 7.16 A design of the job queue portion of the operating system using data encapsulation.

```
m_123
{
    job job_a, job_b;
    ...
    initialize_job_queue ();
    ...
    add_job_to_queue (job_a);
    ...
    remove_job_from_queue (job_b);
    ...
}
```

![](bbox=[0.55, 0.093, 0.9, 0.49])

linear list), then modules m_1, m_2, and m_3 have to be drastically revised. Module m_123 also has to be changed; at the very least, the data structure definition has to be changed.

Now suppose that the design of Figure 7.16 is chosen instead. The module on the right-hand side of the figure has informational cohesion (Section 7.2.7), in that it performs a number of operations on the same data structure. Each operation has its own entry point and exit point and independent code. Module m_encapsulation in Figure 7.16 is an implementation of data encapsulation, that is, a data structure, in this case the job queue, together with the operations to be performed on that data structure. Again, this is an example of separation of concerns—see Section 5.4.

An obvious question to ask at this point is, What is the advantage of designing a product using data encapsulation? This will be answered in two ways, from the viewpoint of development and from the viewpoint of maintenance.

# 7.4.1 Data Encapsulation and Development

Data encapsulation is an example of abstraction. Returning to the job queue example, a data structure (the job queue) has been defined, together with three associated operations (initialize the job queue, add a job to the queue, and delete a job from the queue). The developer can conceptualize the problem at a higher level, the level of jobs and job queues, rather than at the lower level of records or arrays.

The basic theoretical concept behind abstraction, once again, is stepwise refinement. First, a design for the product is produced in terms of high-level concepts such as jobs, job